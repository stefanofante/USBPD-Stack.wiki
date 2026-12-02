# PTN5110 integration

The PTN5110 uses TCPCI over I²C. Read the manufacturer and product identification
before enabling a controller. With the PTN5110, read the 16-bit little-endian
VID at register 0x00, PID at 0x02 and device revision at 0x04. NXP specifies VID
0x1FC9 and PID 0x5110. SLV_ADDR selects one of the seven-bit addresses 0x50
through 0x53. Connect the active-low ALERT pin to the MCU interrupt input.

NXP lists data sheet Rev. 1.6 and errata Rev. 1.0. The errata applies to the
PTN5110NTHQ unpowered-CC test. The vendor describes a circuit workaround for
that hardware variant. [NXP data sheet](https://www.nxp.com/docs/en/data-sheet/PTN5110.pdf) · [NXP errata](https://www.nxp.com/docs/en/errata/ES_PTN5110NTHQ.pdf)

The published USBPD-Stack source began with MCUXpresso 25.06.00. The 26.09.00
middleware includes a PTN5110 VCONN initialization change and a zero-byte
receive-count guard. The December 2026 middleware preview has a separate
release branch. [NXP middleware 26.09.00](https://github.com/nxp-mcuxpresso/mcuxsdk-middleware-usb/tree/release/26.09.00/pd)

## Using a second controller

Firmware can share a C++ port API across controllers. The chip driver owns I²C
registers and native PD state. The board adapter supplies bus, timing, IRQ and
power control. A common Alternate Mode policy can manage discovery, mode
activation and exclusive routing independently of the selected chip. The
board provides the external mux, lane assignment and PHY for each physical
mode. Historical Ellisys reports document their original setup.

[ST-LINE wiki article](https://www.stline.it/wiki/usbpd-stack/) · [Open Lab project](https://www.stline.it/open-lab/usbpd-stack/)
