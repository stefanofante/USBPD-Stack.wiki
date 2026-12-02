# Alternate Modes

## Bind the board hardware

Pass the DisplayPort adapter and extra mode profiles when constructing `usbpd::Ptn5110` or `Fusb302Modes`. For FUSB302B, give the policy to `usbpd::Fusb302` as its third constructor argument. To advertise a PTN5110 UFP mode, also supply the board's Identity VDOs through `Ptn5110Board::identityVdos` and `identityCount`.

| Mode | Wire identifier | Board implementation |
| --- | --- | --- |
| DisplayPort | `0xFF01` | Report supported C/D/E pin assignments and the local video role. Route main link and AUX for the negotiated orientation. Provide HPD level and IRQ handling. |
| VirtualLink | `0x0955` | Supply a dedicated `DisplayPortHardware` adapter for the VirtualLink lane, AUX, USB and HPD routing. |
| Thunderbolt 3 compatibility | `0x8087` | Supply a Thunderbolt hardware profile. The policy checks cable capabilities and handles cable entry when the cable requests it. |
| Native HDMI or MHL | From the board profile | Supply the verified SVID, Mode VDO and Enter Mode payload. Implement any additional commands required by the device profile. |

`DisplayPortHardware::configure()` receives the local video role, one selected assignment and the connector orientation. Return `true` when the path is usable. On failure, return `false` and leave shared pins safe. Make `disable()` safe after partial setup and safe to call again. A UFP can latch HPD IRQ in the interrupt handler and clear it from `takeSinkIrq()` in the poll task. [DisplayPort interface](https://github.com/stefanofante/USBPD-Stack/blob/develop/include/usbpd/displayport.hpp) · [Board profile interface](https://github.com/stefanofante/USBPD-Stack/blob/develop/include/usbpd/alternate_mode.hpp)

## Request and release a mode

```cpp
#include "usbpd/alternate_mode_policy.hpp"
#include "usbpd/port.hpp"

AlternateModeResult requestDisplayPort(usbpd::Port& port)
{
    if (auto* modes = port.modes())
        return modes->requestAlternateMode(AlternateMode::DisplayPort);
    return {AlternateModeStatus::Unavailable, AlternateMode::DisplayPort,
            AlternateMode::None};
}
```

Call the request once from the same task as `port.poll()`. `Accepted` means discovery is queued. Continue polling and read `lastAlternateModeResult()` to observe `Active` or a failure. The reported value is a snapshot of the latest result, so handle it before issuing another request.

| Result | Firmware action |
| --- | --- |
| `NoContract`, `WrongRole` | Wait for an explicit contract or for the appropriate DFP data role. UFP handles requests initiated by its partner. |
| `Unavailable` | Check whether the board installed the matching route and whether the transport supports it. |
| `Conflict` | Check `owner`. Release that mode with `releaseAlternateMode(owner)`, then poll until the reservation is gone before requesting a different mode. |
| `Busy` | Poll the in-flight transaction. Keep the existing route while its transition completes. |
| `PartnerUnsupported`, `CableUnsupported` | Inspect Discover Identity, SVIDs and Modes. For Thunderbolt also check VCONN and the cable endpoint responses. |
| `Rejected`, `Timeout` | Capture the last VDM command, SVID and ACK, NAK or BUSY response. Check whether the port is recovering before retrying. |
| `HardwareFailure` | Inspect the board's mux, retimer, role and orientation callbacks. |

Both discovery and active operation reserve the connector route. Concurrent entries that need that route are refused. For DisplayPort, `getDisplayPortState()` identifies the phase that stalled. Check Discover Modes for pin compatibility, Configure for the selected assignment, then check Status and Attention for HPD. [Alternate Mode API](https://github.com/stefanofante/USBPD-Stack/blob/develop/include/usbpd/alternate_mode_policy.hpp)
