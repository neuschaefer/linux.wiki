_aka. L-320agn Wireless, L-321agn Wireless, L-322agn dual Wireless__

This is the original design; for the redesigned version see [NWAPP2](./LANCOM-NWAPP2).

## Hardware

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


## Firmware

<details><summary>Flash layout</summary>

```
V<adr>/I/R/G/B/S/U/D/e/f/t/H/?>
Flashlayout:16MB_Strataflash
 FE000000      32KiB Loader1
 FE008000       8KiB Romdscr1
 FE00A000      24KiB Unused
 FE010000       8KiB Romdscr2
 FE012000      24KiB Unused
 FE018000     160KiB Loader2
 FE040000     512KiB LCFS
 FE0C0000     512KiB Config
 FE140000     512KiB Accounting
 FE1C0000   14592KiB Firmware
```

</details>

<details><summary>Menus</summary>

```
V<adr>/I/R/G/B/S/U/D/e/f/t/H/?>

Monitor help page
-----------------
 V<adr>  : Dump memory addresses <adr>
 G       : Start active firmware
 I       : Version Info
 U0,U1   : Upload file to Flash-ROM by XMODEM-/CRC
 D0,D1   : Download file by XMODEM-128/1K
 R       : Reboot (Warmstart)

 Bx      : Modify outband bitrate

 E ...*  : Erase menu       * = action required
 F ...   : Firmware menu
 T ...   : Test menu

V<adr>/I/R/G/B/S/U/D/e/f/t/H/?>

If you can read this, you have voided your warranty.
Mon>help
help> 
unknown command! type ? for help

Mon>?
?> 
fs_list                                           list filesystem contents
fs_del       <id>                                 delete file <id>
list_flash                                        detect/list flash roms
q                                                 Quit
;                                                 queue commands
run          <num>                                start firmware #num (0 or 1)
dbg          <dbg_lvl>                            Set debug level 0..n (default==1)
rep          <val>; cmd <args> [;cmd <args>] ...  repeat commands n-times
cb           <addr32>, <data8>                    read and compare byte value from address
cw           <addr32>, <data16>                   read and compare word value from address
cl           <addr32>, <data32>                   read and compare long value from address
rb           <addr32>                             read byte value from address
rw           <addr32>                             read word value from address
rl           <addr32>                             read long value from address
wb           <addr32>,<data8> [,count]            write byte value to address
ww           <addr32>,<data16> [,count]           write word value to address
wl           <addr32>,<data32> [,count]           write long value to address
test_timers                                       test timer system
test_wdog                                         test watchdog
v24_status                                        show V24 status lines
v24_dcd      1|0                                  set V24 DCD signal
v24_dsr      1|0                                  set V24 DSR signal
upload                                            upload UPX-File to flash(X-Modem)
download     start,end                            X-Modem download
led          num,val                              test LED
?                                                 Help
coldboot                                          cold-boot system (if implemented)
d            [base[,len]]                         dump memory block
mmu                                               print mmu regs
clocks                                            print clocks
map                                               print mappings
cr           hostbrg,bus,dev,fct,reg [,data32]    read and optionally compare PCI config reg
cw           hostbrg,bus,dev,fct,reg,val          write PCI config reg
lspci                                             list PCI devices

Mon>
```

</details>


