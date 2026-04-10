_aka. L-321agn Wireless (R2), L-322agn dual Wireless_

This is the redesigned version of the [NWAPP](./LANCOM-NWAPP).

### Ports

- LANCOM console port (RS-232 over mini-DIN 8-pin)
- 1x Gbit Ethernet, PoE enabled, +1 unpopulated port
- 12 V DC
- 1x mPCIe slot (for WLAN), +1 unpopulated slot


Hint for attaching the console cable: The mini-DIN end of a LANCOM console
cable is roughly a cylinder, 2cm long and 1cm in diameter, whose cross-section
is shaped like a half-square, half-circle. The square side should face up while
plugging the cable in. On the enclosure used for the NWAPP2 and many other
models of LANCOM hardware, the up side is slightly concave and has two LEDs;
the down side has four feet.


### Chips

Top side:

- U1: Freescale [MPC8314E](https://www.nxp.com/docs/en/data-sheet/MPC8314EEC.pdf) SoC - powerpc 32-bit, PowerQUICC II, e300 core
- U5/6: 2x NANYA [NT5TU32M16EC-AC](https://static6.arrow.com/aropdfconversion/fb5e7414768d17738f0a2e00005c40150a9a83e4/512mb20ddr220e20die20component20datasheet_u77a.pdf), 512Mb DDR2 SDRAM (128 MiB total)
- U22: Atheros AR8035-A Ethernet PHY
- U21: SIPEX SP3238ECA RS-232 Transciever
- U11: P16C557, PCIe® 2.0 Clock Generator
- U14/15: 2x HC 595A PHCE, [Onsemi MC74HC595A](https://www.onsemi.com/pdf/datasheet/mc74hc595a-d.pdf): 8-Bit Serial-Input/Serial or Parallel-Output Shift Register with Latched 3-State Outputs
- U20: TI SNx4HC165 8-bit parrallel-load shit register (marked `HC165 3H6H701`)
- U16: TI CD54HC221 high-speed CMOS logic dual monostable multivibrator with reset (marked `HJ221 53K`)
- U19: TI SNx4HC74 dual D-type positive-edge-triggered flip-flops with clear/preset (marked `HC74 3C9Y501`)
- U17: ADI ADM708 low-cost microprocessor supervisory circuit (NOTE: the watchdog is not present in this variant)

Bottom side:
- U7: Micron [29F2G08ABAEA](https://media.digikey.com/pdf/Data%20Sheets/Micron%20Technology%20Inc%20PDFs/MT29F2G(08,16)AAD,ABD.pdf), 2Gb ONFI NAND flash (256 MiB)
- U10: TI SNx4LVC08A Quad 2-input AND gates (marked `LC08A 53K`)
- U34: TI SNx4HC4060 14-stage async binary counter/oscillator (marked `550380K HC4060`)
  - acts as watchdog timer
  - using a RC oscillator. R1=`40C` (?), R2=1Ω  → 1.75 kHz
  - the output of pin 1, **2**, or 3 is selected by 10kΩ resistor placement (reset pulse?), goes to both sides of JP5
    - 4.6s period (toggles every 2.3s), 1.8V
    - T7 brings it to 3.6V


### Boot logs

<details><summary>On a device which inexplicably forgot its firmware:</summary>

```
WDG:
@C@ 
memory test:  1 2 3 4 5  OK

Found primary and mirror bbt

NO VALID FIRMWARE!

# FLASHROM-Upload
| LANCOM L-321agn Wireless (R2)
| Copyright (C) LANCOM Systems
| Ver. 4.00.0001 / 12052014 / 132211

Start Xmodem Upload
...

Receive Error

Upload aborted
```
    
</details>


<details>
<summary>Successful boot</summary>
    
```
WDG:
@C@ 
memory test:  1 2 3 4 5  OK

Found primary and mirror bbt

Start firmware #1

ZLoader running..............................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................
Outband-115200 Bit/s OK
```
    
Pressing enter after boot starts the LCOS shell.

</details>


## Jumpers

There are two (usually unpopulated) two-pin headers in the middle of the board,
roughly between the SoC and the Ethernet port. To the left (towards the WiFi
card) and back (towards the ports) is JP3, labelled `DBG`, and to the right and
front is JP5.

- Booting with JP3 (`DBG`) bridged drops you into a little shell, and might
  also disable the internal watchdog in the LANCOM bootloader.
- Shorting JP5 to ground disables the external watchdog (see Chips section)


## Bootloader shell

<details><summary>LANCOM Systems Boot-Loader log</summary>

```
WATCHDOG DISABLED 
Found primary and mirror bbt

NO VALID FIRMWARE!
----------------------------------------------
LANCOM Systems Boot-Loader
Version 4.00.0001 / 12052014 / 132211
Copyright (C) 2012 LANCOM Systems GmbH
 Vendor: LANCOM Systems
 Oem:    
 Device: LANCOM L-321agn Wireless (R2)
 HwId:   NWAPP2
HW-Release: H, PLD-Release: --
CCB clock 133MHz, Core clock 400MHz, VCO clock 267MHz, DDR clock 133MHz LBC Clock 33MHz
Reset cause: 0

Debug-Adapter: absent
phystop: 08000000, ramfirm_end: 08000000
Minimum FW/LD version is 8.82/3.41
Active Firmware: 2
Bitrate = 115200.8N1
V<adr>/I/R/G/B/S/U/D/e/f/t/H/?>

Adr = 00000000, Len=0x80
00000000:  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00 | ................
00000010:  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00 | ................
00000020:  00 00 00 00 00 00 00 00  00 01 F9 E0 00 00 00 00 | ................
00000030:  00 10 00 00 00 10 73 30  00 00 8A 30 48 00 89 F4 | ......s0...0H...
00000040:  00 02 ED 10 00 00 00 04  00 00 00 00 00 00 00 01 | ................
00000050:  FE 00 00 00 FE 02 ED 10  FE 00 00 00 00 00 00 00 | ................
00000060:  34 2E 30 30 3F 00 00 00  00 FF 22 C1 00 00 00 02 | 4.00?.....".....
00000070:  00 02 ED 10 42 00 00 00  60 00 00 00 60 00 00 00 | ....B...`...`...

V<adr>/I/R/G/B/S/U/D/e/f/t/H/?>

Monitor help page
-----------------
 V<adr>  : Dump memory addresses <adr>
 G       : Start active firmware
 I       : Version Info
 U0,U1   : Upload file to Flash-ROM by XMODEM-/CRC
 R       : Reboot (Warmstart)

 Bx      : Modify outband bitrate

 E ...*  : Erase menu       * = action required
 F ...   : Firmware menu
 T ...   : Test menu
```

</details>

Memory can be dumped by repeatedly issuing `V` commands.

The test (`T`) menu has a few more peek/poke commands, as well as `lspci`.


## Memory map

 address  | length    | description
----------|-----------|----------------------
`00000000`| 128 MiB   | RAM
`e0000000`|   1 MiB   | MMIO (relocated by `IMMRBAR`)


## Flash partition layout

 address  | length   | name     | description
----------|----------|----------|----------------------
`00000000`|`00008000`| Loader1  | first stage bootloader
`00008000`|`00078000`| Loader2  | second stage bootloader
`00080000`|`00f80000`| LdrSpare | loader spare (empty)
`01000000`|`0f000000`| YAFFS    | YAFFS file system

NOTE: The YAFFS file system is used by the bootloader to store firmware images.
Unless you patch or replace the bootloader, you can't overwrite it with a
different kind of filesystem. If you need space, try the _loader spare_
partition, and start at 0x100000 (1 MiB mark) to skip the U-Boot environment.

NOTE #2: The board doesn't come with U-Boot, it uses a LANCOM-specific
bootloader. The safe way to run your own code (documented below, in _Installing
custom software_) is to install it into the YAFFS file system, just like LCOS
(LANCOM Operating System) images would normally be installed. Installing U-Boot
in place of LCOS provides a flexible boot flow. _Ideally U-Boot would be
installed as the first-stage bootloader, but I haven't developed an unbricking
tool._


## GPIOs

The MPC8314E has 32 GPIOs. Their usage on the NWAPP2 board is as follows, (#) indicates _active low_ signals:

 function                     | GPIO | GPIO | function
------------------------------|------|------|------------------------------
 software debug mode (#)      |   0  |  16  |
 reset button (#)             |   1  |  17  |
 &nbsp;                       |   2  |  18  | watchdog toggle
 SPI GPIO expander latch clock|   3  |  19  |
 &nbsp;                       |   4  |  20  |
 SPI GPIO expander CS(#) ???  |   5  |  21  |
 &nbsp;                       |   6  |  22  | PHY reset (#)
 PCIe clockgen reset (#)      |   7  |  23  |
 &nbsp;                       |   8  |  24  |
 &nbsp;                       |   9  |  25  |
 board reset                  |  10  |  26  |
 &nbsp;                       |  11  |  27  |
 &nbsp;                       |  12  |  28  |
 &nbsp;                       |  13  |  29  |
 &nbsp;                       |  14  |  30  |
 &nbsp;                       |  15  |  31  |


- Note that the GPIO numbers correspond to bit numbers in IBM bit order,
  e.g. GPIO 0 = mask 0x80000000, GPIO 18 = mask 0x2000.
- The GPIO expander doesn't actually seem to require a chip select. The latch clock
  is enough. LCOS interacts with pin 5 for some reason.


## Watchdogs

- Internal watchdog: write `0x556c`, `0xaa39` to `0xe000020e`
  - This one isn't actually enabled at boot. Linux stays alive without it.
- External watchdog: Toggle GPIO 18 (mask 0x2000) by writing to GPDAT (`0xe0000c08`)


## LEDs

The board has multiple bi-colored LEDs (A=red + B=green), which are
controlled by SPI-connected GPIO expanders. `#` indicates active-low.

 U14                     | pin |  U15
-------------------------|-----|-----------------------------
 LED1A (Power)           |  A  | LED6A
 LED1B                   |  B  |
 LED3A# (WLAN Link)      |  C  | LED7A (ETH)
 LED3B#                  |  D  | LED8A
 LED4A (WLAN Data)       |  E  | LED18A# (Power, top)
 --                      |  F  | LED18B#
 LED5A                   |  G  | LED19A# (WLAN Link, top)
&nbsp;                   |  H  | LED19B#

Note: The green part of LED7 (ETH) is directly connected to the Ethernet PHY and doesn't require any software control.


## PCIe

In L-321 devices, only one of the two mini-PCIe slots is populated.

![pinout diagram for mini-PCIe](https://t.rock-chips.com/en/data/markdown/EN/Images/MINI-PCIE_pin_assignment%EF%BC%88PCIe%C3%971%EF%BC%89.png)


### Repopulating the second PCIe slot

- Soldering the slot itself is fairly straight-forward, but make sure to test for continuity and shorts.
- By default, the 3.3V rail (pin 2) isn't active.
  - Populate L22, which brings 3.3V
  - Populate C293, C294, C295, as well as C291, C292 to stabilize the 3.3V supply
- Add some sort of mounting holes (CN19/13 or CN20/15)


### General notes

- If you're going to use power-hungry peripherals such as a graphics card, make sure your power supply is up to the task
- Mini PCIe cards (e.g. the original ath9k WLAN cards) work under Linux, SATA and USB cards won't
- Mini PCIe [extenders](https://www.aliexpress.com/item/1005006390299167.html) with a "USB" cable, commonly found on Aliexpress/eBay/etc. may cause a Machine Check Exception during MMIO access



## Installing custom software

The LANCOM bootloader makes it possible to install your own code through the
serial port. It will be stored in the internal flash file system. Do not
attempt to write to flash offset 0, or you may end up with a brick.

Hardware prerequisites:

- RS-232 cable and LANCOM console adapter ([12€ on eBay](https://www.ebay.de/itm/255522388557))
- 12V power supply
- Ethernet cable

Software prerequisites:

- A `powerpc` toolchain. Debian's [`gcc-powerpc-linux-gnu`](https://packages.debian.org/trixie/gcc-powerpc-linux-gnu) package works fine.
- `make` and `python3`
- [lancom-flash-tools](https://codeberg.org/neuschaefer/lancom-flash-tools)
- My [U-Boot fork](https://github.com/neuschaefer/u-boot), branch `nwapp2`
- My [Linux fork](https://github.com/neuschaefer/linux), branch `mpc83xx`
- Linux userspace, e.g. [Buildroot](https://buildroot.org/), [Adélie Linux](https://www.adelielinux.org/) or [void-ppc](https://muellers-software.org/void-ppc-support/README)
  - Note that Adélie and void-ppc are (at least in part) built for PowerPC G3/G4, but the _e300_ processor in this device is based on the 603 (aka. G2).
- A console client, such as `busybox microcom`, `minicom`, etc.
- An Xmodem client, such as `sx` from [lrzsz](https://ohse.de/uwe/software/lrzsz.html) or `minicom`

Building U-Boot:

- `cd` _your U-Boot clone_
- `make lancom_nwapp2_defconfig`
- `export CROSS_COMPILE=powerpc-linux-gnu-`
- `CROSS=powerpc-linux-gnu-`; make CC=${CROSS}gcc LD=${CROSS}ld
- you should now have a `u-boot.bin` file of roughly half a megabyte
- depending on the U-Boot branch, you may also have a `u-boot.upx` that be installed directly

Building lolmon (optional):

- `cd` _your lancom-flash-tools clone_
- `cd examples`
- `ln -s` _path to your U-Boot clone_ `uboot`
- `./uboot.sh`
- you should now have a `monitor.upx` file, which includes U-Boot

Installing lolmon/U-Boot through the bootloader:

- Connect your RS-232 cable to the device
- Power it on with the `DBG` jumper set
- The bootloader debug menu (`V<adr>/I/R/G/B/S/U/D/e/f/t/H/?>`) should appear. If it doesn't, press space a few times
- Type `u1` to start a XModem-CRC transfer
- Send `monitor.upx`/`u-boot.upx` to the device, through XModem and detach the console client
  - Example command: `sx -k monitor.upx </dev/ttyUSB0 >/dev/ttyUSB0`
  - Note: The previous two steps may have to be repeated a few times. At least
    in my setup the first transfer is unlikely to succeed (it just stops at
    some point). Starting a transfer and letting it time out may help.
  - To get the debug menu prompt back, press _space_ until it shows up
- After the XModem transfer is successful, attach the console client again
- Optionally, you can verify that your program was installed using the firmware menu (`f`)

Running lolmon/U-Boot:

- Press `g` in the bootloader debug menu, or power the device on without the `DBG` jumper
- To use `lolmon`, press any key within one second; otherwise U-Boot is automatically started
- On the U-Boot shell, you may set [various environment variables](https://docs.u-boot.org/en/latest/usage/environment.html) with `setenv` and persist the environment in flash with `saveenv`
  - For example, for TFTP boot you may want to set `ipaddr`, `serverip` and `bootfile`
  - The Linux kernel command line is stored in `bootargs`. Some recommended options:
    - `console=ttyS0`: Print on the serial port
    - `panic=30`: reboot half a minute after running into a kernel panic
  - Automatic boot is configured through `bootdelay` and `bootcmd`

Building Linux:

- cd _your Linux clone_
- `export ARCH=powerpc`
- `export CROSS_COMPILE=powerpc-linux-gnu-`
- `make mpc83xx_defconfig`
- optionally `make desktop.config` to apply [desktop](https://lenowo.org/viewtopic.php?t=6) defaults
- `make nconfig` to select additional kernel features that you need
- `make image.fit`

Booting Linux via TFTP:

- Set up a TFTP server
- Copy `image.fit` into the TFTP server's root and set it world-readable
- Connect the device to the same network
- On the U-Boot shell:
  - `setenv ipaddr 10.0.0.10` (address of the device)
  - `setenv serverip 10.0.0.1` (address of the TFTP server)
  - `tftp image.fit`
    - Note: the filename is unnecessary if you set the `bootfile` variable
  - `bootm`

Booting Linux from NAND flash:

- Boot to Linux
  - `cat /proc/mtd` to verify that Linux knows the _loader-spare_ partition
  - Transfer `image.fit` to Linux somehow
  - Write `image.fit` to the _loader-spare_ partition (`/dev/mtdblockN`)
- To boot once (in U-Boot):
  - `mtd read loader-spare ${loadaddr} 0 0xf00000` (read 15 MiB from the _loader-spare_ partition into RAM)
  - `bootm`
- To configure auto-boot (in U-Boot):
  - `setenv bootcmd mtd read loader-spare ${loadaddr} 0 0xf00000 \; bootm`
  - `setenv bootdelay 1`
  - `saveenv`

NOTE: If you're going to auto-boot U-Boot (without the debug jumper) make sure
to keep console output at a normal level. U-Boot loglevel 9 ("debug hardware
I/O") can take so long that the watchdog kicks in while U-Boot is still trying
to boot.

Booting from NVMe

- Install an NVMe disk to one of the PCIe slots (normally intended for WiFi cards)
- Configure Buildroot:
  - Enable _/dev management_ using eudev (in _System configuration_)
  - Enable `petitboot` (in _Target packages_ -> _System tools_)
  - Make sure that `BR2_TARGET_GENERIC_GETTY` is off (_Run a getty (login prompt) after boot_, in _System configuration_)
  - Disable `BR2_PACKAGE_EUDEV_ENABLE_HWDB` do save a good chunk of space
  - Enable `e2fsprogs` (in _Target packages_ -> _Filesystem and flash utilities_)
- Configure and build Linux (mostly as above)
  - `make mpc83xx_defconfig nvme-server.config`
  - `make image.fit`
- Install Linux to NAND flash as documented above. This will act as another bootloader stage between U-Boot and the final kernel.
- `setenv bootcmd 'mtd read loader-spare ${loadaddr} 0 0xf00000; sleep 0.2; bootm'`

- Boot the new
- Boot to Buildroot and install Adélie Linux
  - `fdisk` and `mkfs.ext4` to partition the NVMe disk: 1 GiB `/boot` (ext4) + the rest `/` (ext4) recommended
  - [Download](https://www.adelielinux.org/download/) a rootfs and unpack it to the newly created `/` partition
  - chroot into the new system, set your hostname and password
  - install a kernel (TODO), grub (
  - reboot
