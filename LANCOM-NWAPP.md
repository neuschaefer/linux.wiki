_aka. L-320agn Wireless, L-321agn Wireless, L-322agn dual Wireless__

This is the original design; for the redesigned version see [NWAPP2](./LANCOM-NWAPP2).

<details> <summary>Pictures</summary>

![photo, top of PCB](nwapp-top.jpg)

_LANCOM NWAPP.E0, top side_

![photo, bottom of PCB](nwapp-bottom.jpg)

_LANCOM NWAPP.E0, bottom side_

</details>

### Ports

- LANCOM console port (RS-232 over mini-DIN 8-pin)
- 10/100/1000 Mbit/s Ethernet port
- 10/100 Mbit/s Ethernet port
- 12 V DC
- 2 mPCIe slots for WLAN


### Chips

Top side:

- U1: Freescale [MPC8314E](https://www.nxp.com/docs/en/data-sheet/MPC8314EEC.pdf) SoC - powerpc 32-bit, PowerQUICC II, e300 core
- U800, U801: [Nanya NT5DS16M16DS-ST](https://www.datasheets360.com/pdf/-1682071254159630179): 256Mb DDR SDRAM (64 MiB in total)
- U1001: [Marvell 88E1116-NNC1](https://www.marvell.com/content/dam/marvell/en/public-collateral/transceivers/marvell-phys-transceivers-alaska-88e1116r-technical-product-brief-2011-05.pdf): Gigabit Ethernet PHY
- U1101: [Marvell 88E3018-NNC1](https://www.mouser.com/datasheet/2/912/marvell-phys-transceivers-fast-ethernet-88e301x-fu-1360919.pdf): "Fast" Ethernet PHY (100 Mbit/s)
- U401: [TI SN74LVCH16373A](https://www.ti.com/lit/ds/symlink/sn74lvch16373a.pdf?ts=1747320570545): 16-Bit Transparent D-Type Latch With 3-State Outputs
- U1500, U1501: [TI CDx4HC164](https://www.ti.com/lit/gpn/cd74hc164): High-Speed CMOS Logic 8-Bit Serial-In, Parallel-Out Shift Register

Bottom side:

- U900: [Intel StrataFlash JS28F128](https://media.digikey.com/pdf/Data%20Sheets/Intel%20PDFs/28F128,256,320,640J3C.pdf): 256 Mbit CFI NOR flash


### Internal connectors

- JP1500 (`D`) is the debug jumper.
- CN1500 is for flash access
- CN1501 ?
- CN1 is for JTAG, it follows the JTAG/COP pinout:

![Motorola/Freescale/NXP JTAG/COP pinout diagram](./jtag-cop.jpg)
