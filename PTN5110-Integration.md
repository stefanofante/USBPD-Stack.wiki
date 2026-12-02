# Controller bring-up

## Identify the installed controller

Use read-only I²C transactions before configuring the controller. Addresses below are seven-bit values as used by `usbpd::Addresses`. Read both bytes for PTN5110 word registers, least significant byte first.

| Controller | Address | Identity check |
| --- | --- | --- |
| PTN5110 | `0x50`–`0x53` | Register `0x00` holds VID `0x1FC9`; `0x02` holds PID `0x5110`; `0x04` holds device revision. |
| FUSB302B | `0x22`–`0x25` | Register `0x01` holds DEVICE_ID. Bits 7:4 must be `0x9`. Bits 3:2 must equal the configured address minus `0x22`. Bits 1:0 report the revision. |

| Start result | Check |
| --- | --- |
| `InvalidAddress` | Match the strapped address and pass it in seven-bit form. A zero address disables that probe. |
| `Missing` | Check power, common ground, SDA/SCL pull-ups and the ID bytes. An ACK alone is insufficient. |
| `Ambiguous` | Two valid IDs responded. Give the port its actual controller address and disable the unrelated candidate with zero. |
| `BackendUnavailable` | Compile and pass the backend corresponding to the detected controller. |
| `BackendFailed` | Check PTN5110 PHY and board callbacks or the FUSB302B HAL and mode binding. |
| `AlreadyStarted` | Continue polling the active port. |

## Trace attach and negotiation

1. Confirm that ALERT or INT_N is high while idle and can go low. Verify that the GPIO/EXTI configuration uses the correct polarity. On STM32, check that the board callback forwards the pin mask to `PD_PortStm32_DispatchExti()`.
2. Log `state().attached` and `state().contracted` separately. If attachment works, capture Source_Capabilities, Request, Accept and PS_RDY. Check the configured current limit against the offered 5 V PDO.
3. For PTN5110, inspect the TCPCI alert and fault status if the contract repeatedly drops. Review the board VBUS switches and discharge path. For FUSB302B, verify that the board HAL provides chip register reads and writes plus a working millisecond clock.
4. For a mode failure after a successful contract, log the requested mode, route owner and mode result. Follow the [mode diagnostics](Alternate-Modes#request-and-release-a-mode).

## NXP references

The PTN5110 driver retains the MCUXpresso 25.06.00 baseline with selected 26.09.00 fixes to VCONN initialization and zero-length reception handling. For PTN5110NTHQ, consult the errata when investigating unpowered CC behavior. The erratum includes a board circuit workaround. [PTN5110 data sheet](https://www.nxp.com/docs/en/data-sheet/PTN5110.pdf) · [PTN5110NTHQ errata](https://www.nxp.com/docs/en/errata/ES_PTN5110NTHQ.pdf) · [NXP middleware 26.09.00](https://github.com/nxp-mcuxpresso/mcuxsdk-middleware-usb/tree/release/26.09.00/pd)
