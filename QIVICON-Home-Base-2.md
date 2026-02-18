<img alt="photo of the device" src="https://www.digitalzimmer.de/wp-content/uploads/2016/08/QIVICON-Home-Base-2-672x372.jpg" width="30%" align="right"/>

The QIVICON Home Base 2 was sold by Telekom in Germany, and developed by Huawei.

(_Photo from [digitalzimmer.de](https://www.digitalzimmer.de/artikel/news/qivicon-home-base-2-sonos/)_)


## Hardware

<img alt="bottom of PCB photo" src="QIVICON-Home-Base-2/bottom.jpg" width="30%" align="right"/>
<img alt="top of PCB photo" src="QIVICON-Home-Base-2/top.jpg" width="30%" align="right"/>

Chips:

- HiSilicon SD5650T V110 SoC
- [Winbond W25Q80](https://www.alldatasheet.com/datasheet-pdf/view/231256/WINBOND/W25Q80.html): 1 MiB QSPI flash
- [Micron 29F4G](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/5482/MT29FxGxxAxxDAxx_RevQ_Apr2014.pdf): 512 MiB NAND flash
- [Samsung K4B4G1646D-BCK0](https://semiconductor.samsung.com/dram/ddr/ddr3/k4b4g1646d-bck0/): 512&nbsp;MiB DDR3 RAM
- [Silicon Labs EM3587](https://www.silabs.com/documents/public/data-sheets/EM358x.pdf): ZigBee/802.15.4
- [RTL8192](https://datasheet4u.com/pdf-down/R/T/L/RTL8192EU-CG-Realtek.pdf): 802b/g/n USB WLAN
- [RTL8761](https://www.alldatasheet.com/datasheet-pdf/view/1253508/REALTEK/RTL8761ATT-CG.html): Bluetooth controller
- [Microchip/SMSC USB2514](https://www.mouser.com/catalog/specsheets/2514.pdf): USB 2.0 4-port hub
- P24JPVSK: unknown chip manufactured by [ST](https://en.wikipedia.org/wiki/STMicroelectronics)
- HM-MOD-UART-AW-SH-2: Homematic module


### Pinout

<img alt="close-up of SoC, with pin numbers" src="QIVICON-Home-Base-2/soc.jpg" width="30%" align="right"/>

The SD5650T V110 comes in a LQFP256 package.

- Pin 10/11: ??
- Pin 13/14, 16/17: Ethernet (two diffpairs)
- Pin 93/94: some kind of signal @ 3.3V, 12 MHz sample rate, continually transmitting
- Pin 177/178: USB?


### Button

<img alt="board-to-board connection to the button" src="QIVICON-Home-Base-2/button.jpg" width="30%" align="right"/>

The front side of the plastic shell has one feature, namely a large button with
a home symbol and a LED backlight. It is connected to the mainboard through a
5-wire flat cable. Pin 1 is marked by the red wire.

| pin  | function                | polarity                            |
|------|-------------------------|-------------------------------------|
|  1   | white LED               | active high                         |
|  2   | ??? LED                 | active high
|  3   | red LED                 | active high                         |
|  4   | GND                     | --                                  |
|  5   | button pressed          | active low                          |

When power is supplied to the board, the button blinks white for a minute or
so, then it turns off, of shows another pattern to indicate different
conditions.


### Serial port

<img alt="" src="QIVICON-Home-Base-2/uart.jpg" width="30%" align="right"/>

The name of the Homematic module _HM-MOD-UART-AW-SH-2_ implies that it is
connected to a UART, which could potentially be reused for something else
(debugging). The pinout is fortunately documented [online]&nbsp;(although, very
confusingly, the author of that document listed the pins in a random order):

| pin  | function | comments                                           |
|------|----------|----------------------------------------------------|
|  1   | +UB      | supply voltage (3.3V - 5V, I guess)                |
|  2   | GND      |                                                    |
|  3   | C2D      | for programming the module                         |
|  4   | C2CK     |                                                    |
|  5   | TX       | (the module's TX)                                  |
|  6   | RX       |                                                    |

In other words, pin 6 is connected to the SoC's TX line.
Note: Annoyingly this row of pins has a 2 mm pitch rather than the usual 2.54 mm.

[online]: https://media.elv.com/file/142141_hm_rpi_pcb.pdf

<img alt="" src="QIVICON-Home-Base-2/signal.jpg" width="30%" align="right"/>

Boot log:

```
-------------------
- VER5610 bootrom -
-------------------
-
>> hit <ctrl+c> to stop autoboot:0
-
----------------------------------
- Flash type .......... [  NAND  ]
- Boot mode ........... [ NONSEC ]
- Read page0 .......... [   OK   ]
- DDR ................. [   OK   ]
- bootloader .......... [   OK   ]
----------------------------------
-
>> startup bootloader...

DRAM       : 512MB       SYS        : 0xc0c00000
STACK DATA : 0xc0020000  STACK SVC  : 0xc0030000
STACK FIQ  : 0xc0040000  STACK ABT  : 0xc0050000
STACK UND  : 0xc0060000  STACK IRQ  : 0xc0070000
Memory     : total 511.5MB
Memory     : start 0xc2000000 available 64MB
Memory     : code 177KB bss 95KB highmem 416MB 0xc6000000

############
copy 3010080 bytes successful!
Uncompressing Linux... done, booting the kernel.
```

<details><summary>Bootrom interaction</summary>

```
>> hit <ctrl+c> to stop autoboot: 1
bootrom > help

cmd     - usage          - help
------------------------------------------------------------
boot    - boot           - read info from flash and boot
go      - go <addr>      - jump to application at 'addr'
help    - help           - print description of all commands
loady   - loady <addr>   - load file from the serial line
md      - md <addr>      - memory display
mw      - mw <addr>      - memory write
reset   - reset          - system reboot
run     - run <addr>     - execute application at 'addr'

bootrom > md 0x10100000
10100000: 00550224 00000000 00000000 00000006    $.U.............
10100010: 00000001 000009fe 00000000 00100800    ................
10100020: 00000000 00000000 00000000 00100800    ................
10100030: 00000000 00000000 18000000 18000000    ................

bootrom > md 0x10100800
10100800: 56102110 00000000 00000000 00000000    .!.V............
10100810: 00000000 00000000 00000000 00000000    ................
10100820: 00000000 00000000 00000000 00000000    ................
10100830: 00000000 00000000 00000000 00000000    ................
```

</details>

Hitting Ctrl-C a little later spawns another bootloader shell:

```
>> startup bootloader...

DRAM       : 512MB       SYS        : 0xc0c00000 
STACK DATA : 0xc0020000  STACK SVC  : 0xc0030000 
STACK FIQ  : 0xc0040000  STACK ABT  : 0xc0050000 
STACK UND  : 0xc0060000  STACK IRQ  : 0xc0070000 
Memory     : total 511.5MB
Memory     : start 0xc2000000 available 64MB
Memory     : code 177KB bss 95KB highmem 416MB 0xc6000000

hi # 
```

Without any interruption, the second bootloader loads and starts Linux.

After Linux boots, the port is used to talk to the Homematic module so we don't
get any more debug output at that point.


## Future research

- Reading the NAND flash
- Porting modern Linux


## References

- [Linux tree obtained by GPL request](https://github.com/neuschaefer/linux/tree/vendor/telekom-homebase2)
- [Teardown of a different SD5650 device](https://www.edntaiwan.com/teardown-router/)
- [wikidevi page for huawei/hisilicon](https://wikidevi.wi-cat.ru/HiSilicon)
- [SD5650T V110 page](SD5650T-V110)
- [SD56xx tools](https://codeberg.org/neuschaefer/sd56xx/)
