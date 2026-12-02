# Firmware examples

Check out the `develop` branch and run these commands from the repository root. PlatformIO installs the compiler and target SDK. The STM32 examples build FreeRTOS from the corresponding STM32Cube package.

| Target | Build command | Entry point |
| --- | --- | --- |
| Arduino, Adafruit QT Py ESP32-S3 N4R2 | `pio run -e usbpd_example_arduino` | [`setup()` and `loop()`](https://github.com/stefanofante/USBPD-Stack/blob/develop/examples/arduino/main.cpp) |
| ESP-IDF, ESP32-S3-DevKitC-1 8 MB | `pio run -d examples/esp32s3` | [`app_main()`](https://github.com/stefanofante/USBPD-Stack/blob/develop/examples/esp32s3/main/main.cpp) |
| STM32Cube + FreeRTOS, Nucleo F303RE | `pio run -e nucleo_f303re` | [board startup and PD task](https://github.com/stefanofante/USBPD-Stack/tree/develop/examples/stm32) |
| STM32Cube + FreeRTOS, Nucleo F446RE | `pio run -e nucleo_f446re` | [board startup and PD task](https://github.com/stefanofante/USBPD-Stack/tree/develop/examples/stm32) |
| STM32Cube + FreeRTOS, Nucleo H743ZI | `pio run -e nucleo_h743zi` | [board startup and PD task](https://github.com/stefanofante/USBPD-Stack/tree/develop/examples/stm32) |

To use Espressif's CLI, activate an ESP-IDF 5.x shell and run:

```sh
idf.py -C examples/esp32s3 set-target esp32s3
idf.py -C examples/esp32s3 build
```

On Linux, `sh tests/host/run.sh` exercises chip selection, fixed 5 V requests and the PTN5110 DisplayPort transaction using simulated controller callbacks.

## Wire the controller

| Signal | ESP32-S3 examples | Nucleo examples |
| --- | --- | --- |
| SDA | GPIO18 | PB9 |
| SCL | GPIO17 | PB8 |
| PTN5110 ALERT or FUSB302B INT_N | GPIO8 | PB5 |
| I²C clock | 400 kHz | Approximately 100 kHz |

Use external SDA/SCL pull-ups to the I/O rail and connect a common ground. Check the controller board's power, CC and VBUS wiring before attaching a USB-C partner. The default seven-bit addresses are `0x22` for FUSB302B and `0x50` for PTN5110. For a different strap, pass the board's address to `Port::start()` as shown in the [integration guide](Firmware-Integration#start-and-poll).

## Check the result

- **Arduino** prints `USB PD start result 0` for successful startup, followed by `Controller 1` for FUSB302B or `Controller 2` for PTN5110. Open the serial monitor at 115200 baud.
- **ESP-IDF** logs the controller ID at startup and the explicit contract transition after negotiating with a PD Source.
- **STM32** lights the green user LED while an explicit PD contract is active. If it stays dark, use a debugger at `runUsbPdTask()` to distinguish a startup failure from a failed negotiation.

The examples configure a fixed 5 V Sink/UFP. Use a PD-capable Source to verify an explicit contract. To exercise Alternate Mode negotiation on a board with mux, lane and HPD hardware, supply the relevant [mode adapter](Alternate-Modes).
