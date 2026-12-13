# ESP32-S3 Development Manual

A practical learning notebook for the **ESP32-S3-DevKitC-1** using **ESP-IDF** on Windows.

## Learning environment

| Item | Value |
|---|---|
| Development board | ESP32-S3-DevKitC-1 |
| Operating system | Windows |
| ESP-IDF version (installed and tested) | v6.1 |
| Latest stable ESP-IDF (checked 2026-12-13) | v6.1.1 |
| Serial port | COM3 |
| Framework | ESP-IDF |
| Main language | C |
| RTOS | FreeRTOS |

> Board revisions and module variants can differ. Check the markings on your board and its official pinout before connecting external hardware. Never assume every GPIO is available on every board configuration.

## Learning roadmap

1. [ESP32-S3 and ESP-IDF introduction](#1-esp32-s3-and-esp-idf)
2. [Windows development environment](#2-windows-development-environment)
3. [First project: Hello World](#3-first-project-hello-world)
4. [GPIO output: blink an LED](#4-gpio-output-blink-an-led)
5. GPIO input: read a push button
6. FreeRTOS tasks and scheduling
7. UART communication
8. I2C sensors
9. SPI devices and displays
10. Wi-Fi networking
11. HTTP and MQTT
12. Non-volatile storage (NVS)

---

## 1. ESP32-S3 and ESP-IDF

### ESP32-S3

The ESP32-S3 is a microcontroller from Espressif. It includes a dual-core Xtensa LX7 processor, Wi-Fi, Bluetooth LE, GPIO pins, and hardware peripherals.

Common peripherals and interfaces include:

- GPIO: digital input and output
- UART: asynchronous serial communication
- I2C: two-wire communication, often used by sensors
- SPI: synchronous serial communication, often used by displays and memory
- LED PWM: pulse-width modulation for controlling brightness and other outputs
- ADC: analog-to-digital conversion

The exact resources available to an application depend on the chip, module, board design, and pin assignments.

### ESP-IDF

ESP-IDF (Espressif IoT Development Framework) is Espressif's official software development framework.

It provides:

- Hardware drivers and peripheral APIs
- Build and configuration tools
- Flashing and serial-monitor tools
- Networking stacks
- FreeRTOS integration
- Logging and error-handling facilities

### FreeRTOS

ESP-IDF applications commonly use FreeRTOS. A task is an independently scheduled unit of execution. Tasks can delay, communicate through queues, and coordinate with synchronization primitives.

The application entry point is:

```c
void app_main(void)
{
    // Application starts here.
}
```

---

## 2. Windows development environment

ESP-IDF was installed using Espressif's Windows installation process. For ESP-IDF v6.0 and newer, Espressif's recommended installer is the **Espressif Installation Manager (EIM)**, available as a GUI, a CLI, a saved-configuration install, or an offline installer. EIM can be downloaded from Espressif or installed with WinGet.

To move from v6.1 to the latest stable bugfix release (v6.1.1), install that version through EIM. Bugfix releases do not add features or change APIs, so existing projects should only need a rebuild and a retest. After switching, run `idf.py --version` to confirm, then `idf.py fullclean` and `idf.py build` in each project.

Verified environment:

- ESP-IDF: v6.1 (latest stable is v6.1.1, a bugfix release)
- Board: ESP32-S3-DevKitC-1
- Serial port: COM3
- `idf.py --version`: successful

### Open the ESP-IDF terminal

Open the ESP-IDF terminal from the Espressif Installation Manager (EIM) or the installed ESP-IDF shortcut. This terminal configures the environment variables and tool paths required by ESP-IDF.

Check the tools:

```powershell
idf.py --version
python --version
git --version
```

### Connect the board

1. Use a USB data cable.
2. Start with the board's USB-to-UART connector for serial flashing and monitoring.
3. Open Windows Device Manager.
4. Expand **Ports (COM & LPT)**.
5. Confirm the board's serial port. The current setup reports COM3.

The COM number can change when the board is connected to a different USB port or Windows assigns a different device port.

Official references:

- [ESP-IDF Windows setup (ESP32-S3)](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/get-started/windows-setup.html)
- [ESP32-S3-DevKitC-1 user guide](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide.html)

---

## 3. First project: Hello World

Create a workspace and copy the official example:

```powershell
mkdir C:\esp
cd C:\esp

xcopy /e /i "$env:IDF_PATH\examples\get-started\hello_world" hello_world

cd hello_world
idf.py set-target esp32s3
idf.py build
```

Flash and monitor the board:

```powershell
idf.py -p COM3 flash monitor
```

Exit the serial monitor with **Ctrl + ]**.

### Typical project structure

```text
hello_world/
├── CMakeLists.txt
├── main/
│   ├── CMakeLists.txt
│   └── main.c
└── sdkconfig
```

The `main.c` file contains application code. CMake files describe the project and its components. The `sdkconfig` file stores project configuration.

### Build workflow

1. Edit source code.
2. Configure the project if needed.
3. Build with `idf.py build`.
4. Flash with `idf.py -p COM3 flash`.
5. Inspect serial output with `idf.py -p COM3 monitor`.

---

## 4. GPIO output: blink an LED

### Concept

GPIO means General Purpose Input/Output. A GPIO pin configured as an output can drive a digital signal HIGH or LOW, within the electrical limits specified by the chip datasheet.

For this exercise, GPIO4 is used as an example output pin. Verify the board pinout and ensure GPIO4 is not being used by another connected device.

### External LED circuit

Use:

- One ordinary LED
- One 330-ohm series resistor
- Jumper wires

With USB power disconnected, wire:

- GPIO4 → 330-ohm resistor → LED anode (long leg)
- LED cathode (short leg) → GND

The resistor is required to limit LED current. Do not connect an LED directly between a GPIO and ground.

### Source code: main/main.c

```c
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"

#include "driver/gpio.h"
#include "esp_log.h"
#include "esp_err.h"

#define LED_GPIO GPIO_NUM_4

static const char *TAG = "GPIO_LESSON";

void app_main(void)
{
    gpio_config_t io_conf = {
        .pin_bit_mask = (1ULL << LED_GPIO),
        .mode = GPIO_MODE_OUTPUT,
        .pull_up_en = GPIO_PULLUP_DISABLE,
        .pull_down_en = GPIO_PULLDOWN_DISABLE,
        .intr_type = GPIO_INTR_DISABLE
    };

    ESP_ERROR_CHECK(gpio_config(&io_conf));

    ESP_LOGI(TAG, "GPIO LED program started");

    while (1) {
        ESP_ERROR_CHECK(gpio_set_level(LED_GPIO, 1));
        ESP_LOGI(TAG, "LED ON");
        vTaskDelay(pdMS_TO_TICKS(1000));

        ESP_ERROR_CHECK(gpio_set_level(LED_GPIO, 0));
        ESP_LOGI(TAG, "LED OFF");
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}
```

### Component dependencies: main/CMakeLists.txt

The GPIO driver (`driver/gpio.h`) is provided by the `esp_driver_gpio` component, so declare it with `REQUIRES` or `PRIV_REQUIRES`:

```cmake
idf_component_register(
    SRCS "main.c"
    INCLUDE_DIRS "."
    PRIV_REQUIRES esp_driver_gpio
)
```

### Build and flash

```powershell
cd C:\esp\hello_world
idf.py set-target esp32s3
idf.py build
idf.py -p COM3 flash monitor
```

Expected log messages:

```text
I (...) GPIO_LESSON: GPIO LED program started
I (...) GPIO_LESSON: LED ON
I (...) GPIO_LESSON: LED OFF
```

The external LED should turn on for about one second and off for about one second.

### Explanation

| API or setting | Purpose |
|---|---|
| `GPIO_NUM_4` | Selects GPIO4 |
| `GPIO_MODE_OUTPUT` | Configures the pin as an output |
| `gpio_config()` | Applies the GPIO configuration |
| `gpio_set_level()` | Sets the output level |
| `ESP_ERROR_CHECK()` | Checks an ESP-IDF error result |
| `ESP_LOGI()` | Prints an informational log |
| `vTaskDelay()` | Delays the current FreeRTOS task |

`pdMS_TO_TICKS(1000)` converts 1000 milliseconds into FreeRTOS ticks. Using `vTaskDelay()` allows the scheduler to run other ready tasks while this task is delayed.

### Experiment

Change each delay from 1000 ms to 250 ms:

```c
vTaskDelay(pdMS_TO_TICKS(250));
```

Build and flash again. The LED should blink faster.

---

## 5. Troubleshooting notes

### COM port not found

- Check that the USB cable supports data.
- Try another USB port.
- Check Device Manager for the assigned COM port.
- Install the appropriate USB-to-UART driver if Windows reports an unrecognized device.
- Close other serial-monitor applications that may be using the port.

### Flashing fails to connect

- Confirm the selected port.
- Close any other program using the serial port.
- Try the board's download-mode procedure: hold BOOT, press and release RESET, then release BOOT; retry flashing.
- Use the USB-to-UART connector for the initial setup.

### Build fails

- Read the first meaningful compiler or CMake error, not only the final failure line.
- Confirm that the project target is ESP32-S3:
  `idf.py set-target esp32s3`
- Confirm that the GPIO component dependency (`esp_driver_gpio`) is declared in `main/CMakeLists.txt`.

### LED does not blink

- Check LED polarity.
- Confirm the resistor and ground connections.
- Verify the selected GPIO against the board pinout.
- Check serial logs for GPIO configuration errors.
- Confirm that the LED and wiring work with the correct circuit.

---

## 6. Next lessons

Continue the manual with these topics:

- [ ] GPIO input and push-button reading
- [ ] Internal pull-up and pull-down configuration
- [ ] GPIO interrupts and debouncing
- [ ] FreeRTOS tasks, priorities, and delays
- [ ] Queues, semaphores, and mutexes
- [ ] UART communication
- [ ] I2C sensor integration
- [ ] SPI device integration
- [ ] Wi-Fi station mode
- [ ] HTTP client
- [ ] MQTT
- [ ] NVS configuration storage

## References

- [ESP-IDF documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/)
- [ESP32-S3 datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3_datasheet_en.pdf)
- [ESP32-S3-DevKitC-1 user guide](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide.html)
- [ESP-IDF versions and support periods](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/versions.html)
- [ESP-IDF GPIO driver documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/peripherals/gpio.html)

---

*Last reviewed: 2026-12-13 against ESP-IDF v6.1.1 documentation.*

*Learning note: This manual records the setup and lessons covered so far. Update it as each exercise is completed and tested on the physical board.*
