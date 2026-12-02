# C++ firmware integration

## Add the stack to the build

On ESP-IDF, place the following after `idf_component_register()` in the firmware component's `CMakeLists.txt`:

```cmake
include(${USBPD_ROOT}/usbpd.cmake)
usbpd_attach(${COMPONENT_LIB} esp32s3)
```

In a standalone STM32Cube CMake project, call `usbpd_attach(firmware stm32)` after creating the firmware target. Link the Cube HAL and the FreeRTOS kernel, supply their include paths, and define the controller family macro (`STM32F3xx`, `STM32F4xx` or `STM32H7xx`) alongside the exact device macro. Use a 1 kHz FreeRTOS tick on both ports. See [STM32 wiring and task setup](https://github.com/stefanofante/USBPD-Stack/blob/develop/docs/library_usage.md#stm32-nucleo-examples).

For PlatformIO, use the repository's `library.json` source filters or the [example configurations](https://github.com/stefanofante/USBPD-Stack/blob/develop/platformio.ini). Add `pre:third_party/fusb302/platformio.py` with the path relative to the project root to compile the onsemi core. Set `custom_usbpd_root` when the stack lives in a submodule and `custom_usbpd_fusb302_config` to the directory containing the board's `vendor_info.h` and `FSCTypes.h`.

| CMake option | Effect |
| --- | --- |
| `USBPD_ENABLE_FUSB302B=OFF` | Build only the PTN5110 controller path. Exclude the FUSB302B address at startup. |
| `USBPD_FUSB302_CONFIG_DIR` | Use board-supplied `FSCTypes.h` and `vendor_info.h`. |
| `USBPD_FUSB302_CORE_DIR` | Use an alternate core with the adapter's required VDM extensions. |

The default CMake configuration compiles the onsemi core with `FSC_HAVE_SNK`. Review the board's advertised current and power-switch callbacks before changing its power role. [CMake integration](https://github.com/stefanofante/USBPD-Stack/blob/develop/usbpd.cmake) · [onsemi configuration](https://github.com/stefanofante/USBPD-Stack/tree/develop/third_party/fusb302/config)

## Start and poll

Initialize the board I²C transport before calling `start()`. The register reader takes a seven-bit address and returns `true` only after a complete read. Keep the reader, both concrete controller objects and their HAL and mode adapters alive across calls to `poll()`. Pass `phy.base` to the PTN5110 constructor and keep the enclosing platform structure alive. The native driver reads the platform-specific fields from that structure.

```cpp
#include "usbpd/port.hpp"

void reportStartup(usbpd::StartResult result);
void reportContract(bool active);

void runUsbPd(usbpd::RegisterReader& bus, usbpd::Controller& onsemi,
               usbpd::Controller& nxp, void (*waitOneTick)())
{
    usbpd::Port port{bus, &onsemi, &nxp};
    const auto result = port.start({0x22, 0x50});
    reportStartup(result);
    if (result != usbpd::StartResult::Started)
        return;

    bool contracted = false;
    for (;;) {
        port.poll();
        const auto state = port.state();
        if (state.contracted != contracted) {
            contracted = state.contracted;
            reportContract(contracted);
        }
        waitOneTick();
    }
}
```

Use `port.start({0x22, 0})` on a board where only FUSB302B is expected. On Arduino, call `port.poll()` in `loop()`. On ESP-IDF or STM32, run the poll and mode requests in the same task and yield regularly so the native timer callbacks can run. The shipped profiles use `USBPD_PORT_POLLING` and sample ALERT in that task at a 1 ms cadence. With a custom STM32 build using the raw NXP interrupt path, forward `HAL_GPIO_EXTI_Callback()` to `PD_PortStm32_DispatchExti()` at a FreeRTOS-safe interrupt priority.

| Runtime field | Use |
| --- | --- |
| `identity().chip`, `.address`, `.revision` | Log the selected chip, seven-bit address and silicon revision after a successful start. |
| `state().attached` | Type-C attachment detected. |
| `state().contracted` | Explicit PD contract active. Wait for this before requesting an Alternate Mode. |
| `state().source`, `.dfp` | Current power role and data role. Check the data role before initiating a mode. |
| `state().reversed` | CC2 is active. Use the negotiated orientation in the board's mux callback. |

FUSB302B uses one active C++ backend per firmware. If the shared DPM is already owned, startup returns `BackendFailed`. A failed register setup also returns `BackendFailed` and releases the binding. [Port API](https://github.com/stefanofante/USBPD-Stack/blob/develop/include/usbpd/port.hpp) · [Reference board bus](https://github.com/stefanofante/USBPD-Stack/blob/develop/examples/controller_bus.hpp) · [FUSB302B HAL](https://github.com/stefanofante/USBPD-Stack/blob/develop/include/usbpd/fusb302_hal.hpp)

## Source map

| Path | Contents |
| --- | --- |
| `include/usbpd/` and `src/` | C++ port API, controller adapters and common mode policy. |
| `third_party/nxp_pd/src/` | NXP C protocol engine, I²C PHY glue, TCPCI driver and legacy Alternate Mode handlers. |
| `third_party/fusb302/` | FUSB302B C core, board defaults and build integration. |
| `port/` and `support/` | MCU adapter code for timers, GPIO, I²C and OS primitives. |
| `examples/` | Firmware entry points and example board adapters. |
