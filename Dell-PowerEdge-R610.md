This server mainboard has a [WPCM450](https://github.com/neuschaefer/wpcm450/wiki) BMC
running DELL iDRAC firmware.


## UART

Test points for the BMC's debug UART are marked on the board. The pins are as follows:

```
J_IBMC_UART
[] () () ()
1  2  3  4
```

pin  | function
-----|----------------
 1   | 3.3V
 2   | RX
 3   | TX
 4   | GND


The UART is run at 115200 baud.


## Boot log

<details>

```
U-Boot 1.2.0 (Jul 29 2014 - 17:19:26) Avocent (1.13.8) Whoville

Board: WPCM450_01
DRAM:  128 MB
Flash:  2 MB
*** Warning - bad CRC, using default environment

In:    serial
Out:   serial
Err:   serial
MMC:   12 MHz     1 GB
*** no Avocent signature found ***
Net:   LOM0 Gb1
Hit any key to stop autoboot:  0 
*** generated boot status checksum ***
Copying kernel image ... OK
## Booting image at 05100000 ...
   Image Name:   arm-linux
   Image Type:   ARM Linux Kernel Image (uncompressed)
   Data Size:    4479904 Bytes =  4.3 MB
   Load Address: 00008000
   Entry Point:  00008000
   Verifying Checksum ... OK
OK

Starting kernel ...

aess_sdhci mmc0: Got data interrupt 0x00000020 even though no data operation was in progress.
aess_sdhci mmc0: Got data interrupt 0x00400000 even though no data operation was in progress.
aess_sdhci mmc0: Got data interrupt 0x00400020 even though no data operation was in progress.
init started: BusyBox v1.8.2 (2018-06-21 13:40:13 UTC)
starting pid 240, tty '': '/etc/init.d/rcS'
<========= Start H/W watchdog first... =========>
mount: mounting /dev/mtdblock4 on /tmp/spi failed: No such file or directory
mount: mounting /dev/mtdblock4 on /tmp/spi failed: No such file or directory
starting syslogd
Jan  1 00:00:13 (none) syslogd 1.4.2: restart.
Jan  1 00:00:13 (none) kernel: klogd 1.4.2, log source = /proc/kmsg started.
Jan  1 00:00:13 (none) kernel: Cannot find map file.
Jan  1 00:00:13 (none) kernel: No module symbols loaded - kernel modules not enabled. 
Jan  1 00:00:13 (none) kernel: cannot find any symbols, turning off symbol lookups 
Jan  1 00:00:13 (none) kernel: ering platform device 'wpcm450-uart.3'. Parent at platform
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'wpcm450-uart.3'
Jan  1 00:00:13 (none) kernel: bus platform: add device wpcm450-uart.3
Jan  1 00:00:13 (none) kernel: Registering platform device 'wpcm450-uart.4'. Parent at platform
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'wpcm450-uart.4'
Jan  1 00:00:13 (none) kernel: bus platform: add device wpcm450-uart.4
Jan  1 00:00:13 (none) kernel: Registering platform device 'wpcm450-uart.5'. Parent at platform
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'wpcm450-uart.5'
Jan  1 00:00:13 (none) kernel: bus platform: add device wpcm450-uart.5
Jan  1 00:00:13 (none) kernel: Registering platform device 'wpcm450-uart.6'. Parent at platform
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'wpcm450-uart.6'
Jan  1 00:00:13 (none) kernel: bus platform: add device wpcm450-uart.6
Jan  1 00:00:13 (none) kernel: Registering sys device 'cpu0'
Jan  1 00:00:13 (none) kernel: device class 'misc': registering
Jan  1 00:00:13 (none) kernel: bus type 'usb' registered
Jan  1 00:00:13 (none) kernel: device class 'usb_host': registering
Jan  1 00:00:13 (none) kernel: bus usb: add driver usbfs
Jan  1 00:00:13 (none) kernel: usbcore: registered new interface driver usbfs
Jan  1 00:00:13 (none) kernel: device class 'usb_device': registering
Jan  1 00:00:13 (none) kernel: bus usb: add driver hub
Jan  1 00:00:13 (none) kernel: usbcore: registered new interface driver hub
Jan  1 00:00:13 (none) kernel: bus usb: add driver usb
Jan  1 00:00:13 (none) kernel: usbcore: registered new device driver usb
Jan  1 00:00:13 (none) kernel: device class 'input': registering
Jan  1 00:00:13 (none) kernel: device class 'net': registering
Jan  1 00:00:13 (none) kernel: device class 'mem': registering
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'mem'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'kmem'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'null'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'zero'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'full'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'random'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'urandom'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'kmsg'
Jan  1 00:00:13 (none) kernel: NET: Registered protocol family 2
Jan  1 00:00:13 (none) kernel: IP route cache hash table entries: 1024 (order: 0, 4096 bytes)
Jan  1 00:00:13 (none) kernel: TCP established hash table entries: 4096 (order: 3, 32768 bytes)
Jan  1 00:00:13 (none) kernel: TCP bind hash table entries: 4096 (order: 2, 16384 bytes)
Jan  1 00:00:13 (none) kernel: TCP: Hash tables configured (established 4096 bind 4096)
Jan  1 00:00:13 (none) kernel: TCP reno registered
Jan  1 00:00:13 (none) kernel: Registering sysdev class '<NULL>'
Jan  1 00:00:13 (none) kernel: Registering sys device 'timer0'
Jan  1 00:00:13 (none) kernel: NetWinder Floating Point Emulator V0.97 (double precision)
Jan  1 00:00:13 (none) kernel: Registering sysdev class '<NULL>'
Jan  1 00:00:13 (none) kernel: Registering sys device 'timekeeping0'
Jan  1 00:00:13 (none) kernel: Registering sysdev class '<NULL>'
Jan  1 00:00:13 (none) kernel: Registering sys device 'clocksource0'
Jan  1 00:00:13 (none) kernel: audit: initializing netlink socket (disabled)
Jan  1 00:00:13 (none) kernel: audit(0.410:1): initialized
Jan  1 00:00:13 (none) kernel: squashfs: version 3.4 (2008/08/26) Phillip Lougher
Jan  1 00:00:13 (none) kernel: NTFS driver 2.1.28 [Flags: R/O].
Jan  1 00:00:13 (none) kernel: JFFS2 version 2.2. (NAND) (SUMMARY)  © 2001-2006 Red Hat, Inc.
Jan  1 00:00:13 (none) kernel: fuse init (API version 7.8)
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'fuse'
Jan  1 00:00:13 (none) kernel: device class 'bsg': registering
Jan  1 00:00:13 (none) kernel: Block layer SCSI generic (bsg) driver version 0.4 loaded (major 254)
Jan  1 00:00:13 (none) kernel: io scheduler noop registered
Jan  1 00:00:13 (none) kernel: io scheduler anticipatory registered
Jan  1 00:00:13 (none) kernel: io scheduler deadline registered (default)
Jan  1 00:00:13 (none) kernel: io scheduler cfq registered
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'console'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'ptmx'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty0'
Jan  1 00:00:13 (none) kernel: device class 'vc': registering
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'vcs'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'vcsa'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty1'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty2'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty3'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty4'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty5'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty6'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty7'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty8'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty9'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty10'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty11'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty12'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty13'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty14'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty15'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty16'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty17'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty18'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty19'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty20'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty21'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty22'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty23'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty24'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty25'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty26'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty27'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty28'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty29'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty30'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty31'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty32'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty33'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty34'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty35'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty36'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty37'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty38'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty39'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty40'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty41'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty42'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty43'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty44'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty45'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty46'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty47'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty48'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty49'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty50'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty51'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty52'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty53'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty54'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty55'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty56'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty57'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty58'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty59'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty60'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty61'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty62'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'tty63'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'ptyp0'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'ptyp1'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'ptyp2'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'ptyp3'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'ptyp4'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'ptyp5'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'ptyp6'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'ptyp7'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'ttyp0'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'ttyp1'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'ttyp2'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'ttyp3'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'ttyp4'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'ttyp5'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'ttyp6'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'ttyp7'
Jan  1 00:00:13 (none) kernel: device class 'raw': registering
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'rawctl'
Jan  1 00:00:13 (none) kernel: DEV: registering device: ID = 'nvram'
Jan  1 00:00:13 (none) kernel: Non-volatile memory driver v1.2
Jan  1 00:00:13 (none) kernel: bus platform: add driver wpcm450-uart
Jan  1 00:00:13 (none) kernel: platform: Matched Device wpcm450-uart.0 with Driver wpcm450-uart
Jan  1 00:00:13 (none) kernel: platform: Probing driver wpcm450-uart with device wpcm450-uart.0
Jan  1 00:00:14 (none) kernel: wpcm450-uart.0: wpcm450_serial0 at MMIO 0xb8000000 (irq = 7) is a WPCM450
Jan  1 00:00:14 (none) kernel: DEV: registering device: ID = 'wpcm450_serial0'
Jan  1 00:00:14 (none) kernel: bound device 'wpcm450-uart.0' to driver 'wpcm450-uart'
Jan  1 00:00:14 (none) kernel: platform: Bound Device wpcm450-uart.0 to Driver wpcm450-uart
Jan  1 00:00:14 (none) kernel: platform: Matched Device wpcm450-uart.1 with Driver wpcm450-uart
Jan  1 00:00:14 (none) kernel: platform: Probing driver wpcm450-uart with device wpcm450-uart.1
Jan  1 00:00:14 (none) kernel: wpcm450-uart.1: wpcm450_serial1 at MMIO 0xb8000100 (irq = -6) is a WPCM450
Jan  1 00:00:14 (none) kernel: DEV: registering device: ID = 'wpcm450_serial1'
Jan  1 00:00:14 (none) kernel: bound device 'wpcm450-uart.1' to driver 'wpcm450-uart'
Jan  1 00:00:14 (none) kernel: platform: Bound Device wpcm450-uart.1 to Driver wpcm450-uart
Jan  1 00:00:14 (none) kernel: platform: Matched Device wpcm450-uart.2 with Driver wpcm450-uart
Jan  1 00:00:14 (none) kernel: platform: Probing driver wpcm450-uart with device wpcm450-uart.2
Jan  1 00:00:14 (none) kernel: wpcm450-uart.2: wpcm450_serial2 at MMIO 0xb8000100 (irq = -6) is a WPCM450
Jan  1 00:00:14 (none) kernel: DEV: registering device: ID = 'wpcm450_serial2'
Jan  1 00:00:14 (none) kernel: bound device 'wpcm450-uart.2' to driver 'wpcm450-uart'
Jan  1 00:00:14 (none) kernel: platform: Bound Device wpcm450-uart.2 to Driver wpcm450-uart
Jan  1 00:00:14 (none) kernel: platform: Matched Device wpcm450-uart.3 with Driver wpcm450-uart
Jan  1 00:00:14 (none) kernel: platform: Probing driver wpcm450-uart with device wpcm450-uart.3
Jan  1 00:00:14 (none) kernel: wpcm450-uart.3: wpcm450_serial3 at MMIO 0xb8000100 (irq = 8) is a WPCM450
Jan  1 00:00:14 (none) kernel: DEV: registering device: ID = 'wpcm450_serial3'
Jan  1 00:00:14 (none) kernel: bound device 'wpcm450-uart.3' to driver 'wpcm450-uart'
Jan  1 00:00:14 (none) kernel: platform: Bound Device wpcm450-uart.3 to Driver wpcm450-uart
Jan  1 00:00:14 (none) kernel: platform: Matched Device wpcm450-uart.4 with Driver wpcm450-uart
Jan  1 00:00:14 (none) kernel: platform: Probing driver wpcm450-uart with device wpcm450-uart.4
Jan  1 00:00:14 (none) kernel: wpcm450-uart.4: wpcm450_serial4 at MMIO 0xb8000100 (irq = 8) is a WPCM450
Jan  1 00:00:14 (none) kernel: DEV: registering device: ID = 'wpcm450_serial4'
Jan  1 00:00:14 (none) kernel: bound device 'wpcm450-uart.4' to driver 'wpcm450-uart'
Jan  1 00:00:14 (none) kernel: platform: Bound Device wpcm450-uart.4 to Driver wpcm450-uart
Jan  1 00:00:14 (none) kernel: platform: Matched Device wpcm450-uart.5 with Driver wpcm450-uart
Jan  1 00:00:14 (none) kernel: platform: Probing driver wpcm450-uart with device wpcm450-uart.5
Jan  1 00:00:14 (none) kernel: wpcm450-uart.5: wpcm450_serial5 at MMIO 0xb8000100 (irq = -6) is a WPCM450
Jan  1 00:00:14 (none) kernel: DEV: registering device: ID = 'wpcm450_serial5'
Jan  1 00:00:14 (none) kernel: bound device 'wpcm450-uart.5' to driver 'wpcm450-uart'
Jan  1 00:00:14 (none) kernel: platform: Bound Device wpcm450-uart.5 to Driver wpcm450-uart
Jan  1 00:00:14 (none) kernel: platform: Matched Device wpcm450-uart.6 with Driver wpcm450-uart
Jan  1 00:00:14 (none) kernel: platform: Probing driver wpcm450-uart with device wpcm450-uart.6
Jan  1 00:00:14 (none) kernel: wpcm450-uart.6: wpcm450_serial6 at MMIO 0xb8000100 (irq = 8) is a WPCM450
Jan  1 00:00:14 (none) kernel: DEV: registering device: ID = 'wpcm450_serial6'
Jan  1 00:00:14 (none) kernel: bound device 'wpcm450-uart.6' to driver 'wpcm450-uart'
Jan  1 00:00:14 (none) kernel: platform: Bound Device wpcm450-uart.6 to Driver wpcm450-uart
Jan  1 00:00:14 (none) kernel: RAMDISK driver initialized: 1 RAM disks of 8192K size 1024 blocksize
Jan  1 00:00:14 (none) kernel: loop: module loaded
Jan  1 00:00:14 (none) kernel: nbd: registered device at major 43
Jan  1 00:00:14 (none) kernel: DEV: registering device: ID = 'lo'
Jan  1 00:00:14 (none) kernel: DEV: registering device: ID = 'eth0'
waitforaim: AIM started sec:13 usec:922289 ended: sec:14 usec::323624 elapsed:0.401335
Jan  1 00:00:14 (none) kernel: WPCM450 Ethernet(eth0) External PHY driver Ver 2.0(by NS24 Zmsong) initial successfully! 
Jan  1 00:00:14 (none) kernel: WPCM450 Ethernet driver: MAC Address = 14:fe:b5:d0:4e:b7
Jan  1 00:00:14 (none) kernel: DEV: registering device: ID = 'eth1'
Jan  1 00:00:14 (none) kernel: WPCM450 Ethernet(eth1) NCSI driver Ver 2.0(by NS24 Zmsong) initial successfully! 
Jan  1 00:00:14 (none) kernel: DEV: registering device: ID = 'eth2'
Jan  1 00:00:14 (none) kernel: WPCM450 Ethernet(eth2) NCSI driver Ver 2.0(by NS24 Zmsong) initial successfully! 
Jan  1 00:00:14 (none) kernel: DEV: registering device: ID = 'eth3'
Jan  1 00:00:14 (none) kernel: WPCM450 Ethernet(eth3) NCSI driver Ver 2.0(by NS24 Zmsong) initial successfully! 
Jan  1 00:00:14 (none) kernel: DEV: registering device: ID = 'eth4'
Jan  1 00:00:14 (none) kernel: WPCM450 Ethernet(eth4) NCSI driver Ver 2.0(by NS24 Zmsong) initial successfully! 
Jan  1 00:00:14 (none) kernel: DEV: registering device: ID = 'eth5'
Jan  1 00:00:14 (none) kernel: WPCM450 Ethernet(eth5) NCSI driver Ver 2.0(by NS24 Zmsong) initial successfully! 
Jan  1 00:00:14 (none) kernel: device class 'mtd': registering
Jan  1 00:00:14 (none) kernel: Creating 3 MTD partitions on "SST25VF016":
Jan  1 00:00:14 (none) kernel: 0x00000000-0x00040000 : "Whoville SPI NOR Flash Partition 0 (U-BOOT)"
Jan  1 00:00:14 (none) kernel: CLASS: registering class device: ID = 'mtd0'
Jan  1 00:00:14 (none) kernel: class_uevent - name = mtd0
Jan  1 00:00:14 (none) kernel: class_device_create_uevent called for mtd0
Jan  1 00:00:14 (none) kernel: CLASS: registering class device: ID = 'mtd0ro'
Jan  1 00:00:14 (none) kernel: class_uevent - name = mtd0ro
Jan  1 00:00:14 (none) kernel: class_device_create_uevent called for mtd0ro
Jan  1 00:00:14 (none) kernel: 0x00040000-0x00100000 : "Whoville SPI NOR Flash Partition 1 (Private Storage)"
Jan  1 00:00:14 (none) kernel: CLASS: registering class device: ID = 'mtd1'
Jan  1 00:00:14 (none) kernel: class_uevent - name = mtd1
Jan  1 00:00:14 (none) kernel: class_device_create_uevent called for mtd1
Jan  1 00:00:14 (none) kernel: CLASS: registering class device: ID = 'mtd1ro'
Jan  1 00:00:14 (none) kernel: class_uevent - name = mtd1ro
Jan  1 00:00:14 (none) kernel: class_device_create_uevent called for mtd1ro
Jan  1 00:00:14 (none) kernel: 0x00100000-0x00200000 : "Whoville SPI NOR Flash Partition 2 "
Jan  1 00:00:14 (none) kernel: CLASS: registering class device: ID = 'mtd2'
Jan  1 00:00:14 (none) kernel: class_uevent - name = mtd2
Jan  1 00:00:14 (none) kernel: class_device_create_uevent called for mtd2
Jan  1 00:00:14 (none) kernel: CLASS: registering class device: ID = 'mtd2ro'
Jan  1 00:00:14 (none) kernel: class_uevent - name = mtd2ro
Jan  1 00:00:14 (none) kernel: class_device_create_uevent called for mtd2ro
Jan  1 00:00:14 (none) kernel: device class 'usbmon': registering
Jan  1 00:00:14 (none) kernel: DEV: registering device: ID = 'usbmon0'
Jan  1 00:00:14 (none) kernel: DEV: registering device: ID = 'aess_wdtdrv'
Jan  1 00:00:14 (none) kernel: mknod /dev/aess_wdtdrv c 10 130
Jan  1 00:00:14 (none) kernel: bus type 'mmc' registered
Jan  1 00:00:14 (none) kernel: device class 'mmc_host': registering
Jan  1 00:00:14 (none) kernel: bus mmc: add driver mmcblk
Jan  1 00:00:14 (none) kernel: aess_sdhci: Secure Digital Host Controller Interface driver 0.23.1.17w
Jan  1 00:00:14 (none) kernel: bus platform: add driver aess_sdhci
Jan  1 00:00:14 (none) kernel: Registering platform device 'aess_sdhci'. Parent at platform
Jan  1 00:00:14 (none) kernel: DEV: registering device: ID = 'aess_sdhci'
Jan  1 00:00:14 (none) kernel: bus platform: add device aess_sdhci
Jan  1 00:00:14 (none) kernel: platform: Matched Device aess_sdhci with Driver aess_sdhci
Jan  1 00:00:14 (none) kernel: platform: Probing driver aess_sdhci with device aess_sdhci
Jan  1 00:00:14 (none) kernel: DEV: registering device: ID = 'mmc0'
Jan  1 00:00:14 (none) kernel: mmc0: SDHCI at slot 0 irq 3 PIO
Jan  1 00:00:14 (none) kernel: aess_sdhci mmc0: Got data interrupt 0x00000020 even though no data operation was in progress.
Jan  1 00:00:14 (none) kernel: aess_sdhci: ============== REGISTER DUMP ==============
Jan  1 00:00:14 (none) kernel: aess_sdhci: Sys addr: 0x00000000 | Version:  0x00000a01
Jan  1 00:00:14 (none) kernel: aess_sdhci: Blk size: 0x00000000 | Blk cnt:  0x00000000
Jan  1 00:00:14 (none) kernel: aess_sdhci: Command:  0x0000061b | SW Reset: 0x00000000
Jan  1 00:00:14 (none) kernel: aess_sdhci: Argument: 0x03b90101 | Trn mode: 0x00000000
Jan  1 00:00:14 (none) kernel: aess_sdhci: Present:  0x01f20a02 | Host ctl: 0x00000001
Jan  1 00:00:14 (none) kernel: aess_sdhci: Power:    0x0000000f | Blk gap:  0x00000000
Jan  1 00:00:14 (none) kernel: aess_sdhci: Wake-up:  0x00000000 | Clock:    0x00008007
Jan  1 00:00:14 (none) kernel: aess_sdhci: Timeout:  0x00000000 | Int stat: 0x00408001
Jan  1 00:00:14 (none) kernel: aess_sdhci: Int enab: 0x00ff00fb | Sig enab: 0x00ff00fb
Jan  1 00:00:14 (none) kernel: aess_sdhci: AC12 err: 0x00000000 | Slot int: 0x00000000
Jan  1 00:00:14 (none) kernel: aess_sdhci: Caps:     0x01e030b0 | Max curr: 0x00000080
Jan  1 00:00:14 (none) kernel: aess_sdhci: ===========================================
Jan  1 00:00:14 (none) kernel: aess_sdhci mmc0: Got data interrupt 0x00400000 even though no data operation was in progress.
Jan  1 00:00:14 (none) kernel: aess_sdhci: ============== REGISTER DUMP ==============
Jan  1 00:00:14 (none) kernel: aess_sdhci: Sys addr: 0x00000000 | Version:  0x00000a01
Jan  1 00:00:14 (none) kernel: aess_sdhci: Blk size: 0x00000000 | Blk cnt:  0x00000000
Jan  1 00:00:14 (none) kernel: aess_sdhci: Command:  0x0000061b | SW Reset: 0x00000000
Jan  1 00:00:14 (none) kernel: aess_sdhci: Argument: 0x03b90101 | Trn mode: 0x00000000
Jan  1 00:00:14 (none) kernel: aess_sdhci: Present:  0x01f20000 | Host ctl: 0x00000001
Jan  1 00:00:14 (none) kernel: aess_sdhci: Power:    0x0000000f | Blk gap:  0x00000000
Jan  1 00:00:14 (none) kernel: aess_sdhci: Wake-up:  0x00000000 | Clock:    0x00008007
Jan  1 00:00:15 (none) kernel: aess_sdhci: Timeout:  0x00000000 | Int stat: 0x00000000
Jan  1 00:00:15 (none) kernel: aess_sdhci: Int enab: 0x00ff00fb | Sig enab: 0x00ff00fb
Jan  1 00:00:15 (none) kernel: aess_sdhci: AC12 err: 0x00000000 | Slot int: 0x00000000
Jan  1 00:00:15 (none) kernel: aess_sdhci: Caps:     0x01e030b0 | Max curr: 0x00000080
Jan  1 00:00:15 (none) kernel: aess_sdhci: ===========================================
Jan  1 00:00:15 (none) kernel: aess_sdhci mmc0: Got data interrupt 0x00400020 even though no data operation was in progress.
Jan  1 00:00:15 (none) kernel: aess_sdhci: ============== REGISTER DUMP ==============
Jan  1 00:00:15 (none) kernel: aess_sdhci: Sys addr: 0x00000000 | Version:  0x00000a01
Jan  1 00:00:15 (none) kernel: aess_sdhci: Blk size: 0x00000000 | Blk cnt:  0x00000000
Jan  1 00:00:15 (none) kernel: aess_sdhci: Command:  0x0000061b | SW Reset: 0x00000000
Jan  1 00:00:15 (none) kernel: aess_sdhci: Argument: 0x03b70101 | Trn mode: 0x00000000
Jan  1 00:00:15 (none) kernel: aess_sdhci: Present:  0x01f20a02 | Host ctl: 0x00000001
Jan  1 00:00:15 (none) kernel: aess_sdhci: Power:    0x0000000f | Blk gap:  0x00000000
Jan  1 00:00:15 (none) kernel: aess_sdhci: Wake-up:  0x00000000 | Clock:    0x00000107
Jan  1 00:00:15 (none) kernel: aess_sdhci: Timeout:  0x00000000 | Int stat: 0x00000000
Jan  1 00:00:15 (none) kernel: aess_sdhci: Int enab: 0x00ff00fb | Sig enab: 0x00ff00fb
Jan  1 00:00:15 (none) kernel: aess_sdhci: AC12 err: 0x00000000 | Slot int: 0x00000000
Jan  1 00:00:15 (none) kernel: aess_sdhci: Caps:     0x01e030b0 | Max curr: 0x00000080
Jan  1 00:00:15 (none) kernel: aess_sdhci: ===========================================
Jan  1 00:00:15 (none) kernel: mmc0: new high speed MMC card at address 0001
Jan  1 00:00:15 (none) kernel: DEV: registering device: ID = 'mmc0:0001'
Jan  1 00:00:15 (none) kernel: bus mmc: add device mmc0:0001
Jan  1 00:00:15 (none) kernel: mmc: Matched Device mmc0:0001 with Driver mmcblk
Jan  1 00:00:15 (none) kernel: mmc: Probing driver mmcblk with device mmc0:0001
Jan  1 00:00:15 (none) kernel: mmcblk0: mmc0:0001 HYNIX  1976320KiB 
Jan  1 00:00:15 (none) kernel:  mmcblk0: p1 p2 p3 p4 < p5 p6 p7 >
Jan  1 00:00:15 (none) kernel: bound device 'mmc0:0001' to driver 'mmcblk'
Jan  1 00:00:15 (none) kernel: mmc: Bound Device mmc0:0001 to Driver mmcblk
Jan  1 00:00:15 (none) kernel: bound device 'aess_sdhci' to driver 'aess_sdhci'
Jan  1 00:00:15 (none) kernel: platform: Bound Device aess_sdhci to Driver aess_sdhci
Jan  1 00:00:15 (none) kernel: IPv4 over IPv4 tunneling driver
Jan  1 00:00:15 (none) kernel: DEV: registering device: ID = 'tunl0'
Jan  1 00:00:15 (none) kernel: TCP cubic registered
Jan  1 00:00:15 (none) kernel: NET: Registered protocol family 1
Jan  1 00:00:15 (none) kernel: NET: Registered protocol family 17
Jan  1 00:00:15 (none) kernel: NET: Registered protocol family 15
Jan  1 00:00:15 (none) kernel: 802.1Q VLAN Support v1.8 Ben Greear <greearb@candelatech.com>
Jan  1 00:00:15 (none) kernel: All bugs added by David S. Miller <davem@redhat.com>
Jan  1 00:00:15 (none) kernel: driver_probe_done: probe_count = 0
Jan  1 00:00:15 (none) kernel: VFS: Mounted root (cramfs filesystem) readonly.
Jan  1 00:00:15 (none) kernel: Freeing init memory: 116K
Jan  1 00:00:15 (none) kernel: JFFS2 notice: (259) jffs2_build_xattr_subsystem: complete building xattr subsystem, 0 of xdatum (0 unchecked, 0 orphan) and 0 of xref (0 dead, 0 orphan) found.
Jan  1 00:00:15 (none) kernel: JFFS2 notice: (261) jffs2_build_xattr_subsystem: complete building xattr subsystem, 0 of xdatum (0 unchecked, 0 orphan) and 0 of xref (0 dead, 0 orphan) found.
Jan  1 00:00:15 (none) kernel: KN:init_aess_mem_module
Jan  1 00:00:15 (none) kernel: mknod /dev/aess_eventhandlerdrv c 252 0
Jan  1 00:00:15 (none) kernel: mknod /dev/vkcs c 251 0
Jan  1 00:00:15 (none) kernel: aess_kcsdrv: no version for "aess_generate_driver_event" found: kernel tainted.
Jan  1 00:00:15 (none) kernel: LPC Reset Interrupt
Jan  1 00:00:15 (none) kernel: mknod /dev/aess_kcsdrv c 250 0
Jan  1 00:00:15 (none) kernel: mknod /dev/aess_memdrv c 249 0
Jan  1 00:00:15 (none) kernel: mknod /dev/aess_biospostdrv c 248 0
Jan  1 00:00:15 (none) kernel: mknod /dev/aess_gpiodrv c 247 0
Jan  1 00:00:15 (none) kernel: mknod /dev/aess_dynairqdrv c 246 0
Jan  1 00:00:15 (none) kernel: mknod /dev/aess_i2cdrv c 245 0
Jan  1 00:00:15 (none) kernel: mknod /dev/aess_pecisensordrv c 244 0
Jan  1 00:00:15 (none) kernel: mknod /dev/aess_adcsensordrv c 243 0
Jan  1 00:00:15 (none) kernel: mknod /dev/aess_aesdrv c 242 0
Jan  1 00:00:15 (none) kernel: mknod /dev/aess_fansensordrv c 241 0
Jan  1 00:00:15 (none) kernel: mknod /dev/aess_pwmdrv c 240 0
Jan  1 00:00:15 (none) kernel: mknod /dev/aess_sspidrv c 239 0
Jan  1 00:00:15 (none) kernel: NET: Registered protocol family 10
Jan  1 00:00:15 (none) kernel: start init aess_mem_driver
Jan  1 00:00:15 (none) kernel: finish init aess_mem_driver
Starting debug for AIMLIB-ipmiSystemCallAgent
aim_init() - szComponentName:ipmiSystemCallAgent ulProgNum:536872532
rpcCallbackService() - calling svc_run to wait for rpc callbacks for socket:/tmp/rpSocketCB536872532 in thread ID: 16386 process ID: 417
aim_function_register() - result:0
Install bonding module
Jan  1 00:00:19 (none) kernel: Ethernet Channel Bonding Driver: v3.1.3 (June 13, 2007)
Jan  1 00:00:19 (none) kernel: bonding: MII link monitoring set to 200 ms
Jan  1 00:00:19 (none) kernel: DEV: registering device: ID = 'bond0'
Jan  1 00:00:19 (none) kernel: KN:start init aess_eventhandler_driver
Jan  1 00:00:19 (none) kernel: KN:finish init aess_eventhandler_driver!
rpc_aim_callback_function_1_svc() - szFunctionName:SystemCallImp nSize:49 nMaxSize: 4
rpc_aim_callback_function_1_svc() - returned from pFunctionCallback result:0
rpc_aim_callback_function_1_svc() - result == SUCCESS, callbackData size: 4
rpc_aim_callback_function_1_svc() - szFunctionName:SystemCallImp nSize:51 nMaxSize: 4
rpc_aim_callback_function_1_svc() - returned from pFunctionCallback result:0
rpc_aim_callback_function_1_svc() - result == SUCCESS, callbackData size: 4
rpc_aim_callback_function_1_svc() - szFunctionName:SystemCallImp nSize:50 nMaxSize: 4
rpc_aim_callback_function_1_svc() - returned from pFunctionCallback result:0
rpc_aim_callback_function_1_svc() - result == SUCCESS, callbackData size: 4
rpc_aim_callback_function_1_svc() - szFunctionName:SystemCallImp nSize:52 nMaxSize: 4
0xb000003c <- 0000036e

rpc_aim_callback_function_1_svc() - returned from pFunctionCallback result:0
rpc_aim_callback_function_1_svc() - result == SUCCESS, callbackData size: 4
composite_init() Desc: USB Composite Device
Jan  1 00:00:20composite_init() Name: g_composite
 (none) kernel: composite_init() Version: 20120430
composite_init() Desc: USB Composite Device
Jan  1 00:00:20 (none) kernel: composite_init() Name: g_composite
Jan  1 00:00:20 (none) kernel: composite_init() Version: 20120430
ci13410_init() Desc: CHIPIDEA ci13410 HS USB Peripheral Controller
Jan  1 00:00:20 (none) kernel: ci13410_init() Desc: CHIPIDEA ci13410 HS USB Peripheral Controller
ci13410_init() Name: g_ci13410_hs
Jan  1 00:00:20ci13410_init() Version: 20090511
 (none) kernel: ci13410_init() Name: g_ci13410_hs
Jan  1 00:00:20 (none) kernel: ci13410_init() Version: 20090511
Jan  1 00:00:20 (none) kernel: Registering platform device 'g_ci13410_hs.0'. Parent at platform
Jan  1 00:00:20 (none) kernel: DEV: registering device: ID = 'g_ci13410_hs.0'
Jan  1 00:00:20 (none) kernel: bus platform: add device g_ci13410_hs.0
Jan  1 00:00:20 (none) kernel: bus platform: add driver g_ci13410_hs
Jan  1 00:00:20 (none) kernel: platform: Matched Device g_ci13410_hs.0 with Driver g_ci13410_hs
Jan  1 00:00:20 (none) kernel: platform: Probing driver g_ci13410_hs with device g_ci13410_hs.0
Jan  1 00:00:20 (none) kernel: DEV: registering device: ID = 'gadget'
Jan  1 00:00:20 (none) kernel: usb_gadget_register_driver() bind to driver 'g_composite' SUCCESSFUL
Jan  1 00:00:20 (none) kernel: bound device 'g_ci13410_hs.0' to driver 'g_ci13410_hs'
Jan  1 00:00:20 (none) kernel: platform: Bound Device g_ci13410_hs.0 to Driver g_ci13410_hs
rpc_aim_callback_function_1_svc() - szFunctionName:SystemCallImp nSize:21 nMaxSize: 4
rpc_aim_callback_function_1_svc() - returned from pFunctionCallback result:0
rpc_aim_callback_function_1_svc() - result == SUCCESS, callbackData size: 4
Jan  1 00:00:21 (none) kernel: g_mass_storage: msd_init() Desc: Mass Storage Function
Jan  1 00:00:21 (none) kernel: g_mass_s_usb_composite_register(): bind to driver 'g_mass_storage' SUCCESSFUL
torage: msd_init() Name: g_mass_storage
Jan  1 00:00:21 (none) kernel: g_mass_storage: msd_init() Version: 20120912
Jan  1 00:00:21 (none) kernel: _usb_composite_register()
Jan  1 00:00:21 (none) kernel: g_mass_storage: msd_bind() Using Major Number 238
Jan  1 00:00:21 (none) kernel: _usb_composite_register(): bind to driver 'g_mass_storage' SUCCESSFUL
true/etc/sysapps_script/S_4000_RemotePresence.sh: line 74: //: Permission denied
Log level AVCT_LOG_ERROR enabled
Log level AVCT_LOG_WARNING enabled
USB keyboard driver '/dev/avct/usb_keyboard' failed to open with 'No such file or directory'.
USB mouse driver '/dev/avct/usb_mouse' failed to open with 'No such file or directory'.
/dev/mmcblk0p7: Superblock last mount time is in the future.  FIXED.
/dev/mmcblk0p7: Superblock last write time is in the future.  FIXED.
/dev/mmcblk0p7 was not cleanly unmounted, check forced.
USB keyboard driver '/dev/avct/usb_keyboard' failed to open with 'No such file or directory'.
USB mouse driver '/dev/avct/usb_mouse' failed to open with 'No such file or directory'.
VDiskHandler() - Invalid device file for interface exiting...
AddStore() - Failed to open store path ().
AddStore() - Failed to open store path (/tmp/images).
AddStore() - Failed to open store path (/tmp/vfk).
AddStore() - Failed to open store path ().
rpc_aim_callback_function_1_svc() - szFunctionName:SystemCallImp nSize:59 nMaxSize: 4
/dev/mmcblk0p7: 21/576 files (23.8% non-contiguous), 178265/181247 blocks
Library exited with a failure.
rpc_aim_callback_function_1_svc() - returned from pFunctionCallback result:0
rpc_aim_callback_function_1_svc() - result == SUCCESS, callbackData size: 4
e2fsck 1.40.7 (28-Feb-2008)
/dev/mmcblk0p7: clean, 21/576 files, 178265/181247 blocks
EXT2-fs warning (device mmcblk0p7): ext2_fill_super: mounting ext3 filesystem as ext2
Jan  1 00:00:25 (none) kernel: EXT2-fs warning (device mmcblk0p7): ext2_fill_super: mounting ext3 filesystem as ext2
/dev/mmcblk0p6: Superblock last mount time is in the future.  FIXED.
/dev/mmcblk0p6: Superblock last write time is in the future.  FIXED.
/dev/mmcblk0p6 was not cleanly unmounted, check forced.
/dev/mmcblk0p6: 12/128 files (8.3% non-contiguous), 61568/65535 blocks
e2fsck 1.40.7 (28-Feb-2008)
/dev/mmcblk0p6: clean, 12/128 files, 61568/65535 blocks
Get Image Info for index 0.

######## start ipmiextd ########

rpc_aim_callback_function_1_svc() - szFunctionName:SystemCallImp nSize:26 nMaxSize: 4
rpc_aim_callback_function_1_svc() - returned from pFunctionCallback result:0
rpc_aim_callback_function_1_svc() - result == SUCCESS, callbackData size: 4
rpc_aim_callback_function_1_svc() - szFunctionName:SystemCallImp nSize:20 nMaxSize: 4
rpc_aim_callback_function_1_svc() - returned from pFunctionCallback result:0
rpc_aim_callback_function_1_svc() - result == SUCCESS, callbackData size: 4
AvmpSend - Client 0, Already closed
mknod /dev/aess_timerdrv c 237 0
Jan  1 00:00:29 (none) kernel: mknod /dev/aess_timerdrv c 237 0

#########################################################
# NETWORK CONFIG SCRIPT START
#########################################################
OLD_DDNS_ENABLED=
OLD_HOST_NAME=
OLD_DOMAIN_NAME=
OLD_V4_ADDR=
OLD_V4_DNS1=
OLD_V4_DNS2=
OLD_V6_DNS1=
OLD_V6_DNS2=
OLD_V6_ADDR1=
OLD_V6_ADDR2=
OLD_V6_ADDR_LINK=
Reading curent configuration...
DDNS_ENABLED=no
IFACE_ENABLED=yes
V4_ENABLED=yes
V4_ADDR=0.0.0.0
V4_DNS1=0.0.0.0
V4_DNS2=0.0.0.0
HOST_NAME=idrac-1HR805J
DOMAIN_NAME=
V6_ENABLE=
V6_ADDR1=N/A
V6_ADDR2=
V6_ADDR_LINK=N/A
V6_DNS1=N/A
V6_DNS2=N/A
OLD_V4_DDNS_ENABLED=no
V4_DDNS_ENABLED=no
V4_DDNS_NEED_UNREGISTER=no
V4_DDNS_NEED_REGISTER=no
OLD_V6_DDNS_ENABLED=no
V6_DDNS_ENABLED=no
V6_DDNS_NEED_UNREGISTER=no
V6_DDNS_NEED_REGISTER=no
Disabling all network interfaces...
Jan  1 00:00:30 (none) kernel: ADDRCONF(NETDEV_UP): bond0: link is not ready
mknod /dev/aess_spidrv c 236 0
Jan  1 00:00:30 (none) kernel: mknod /dev/aess_spidrv c 236 0

NIC Driver: ResetP()**

Jan  1 00:00:31 (none) kernel: 
NIC Driver:scan phy address**


Jan  1 00:00:31 (none) kernel: NIC Driver: RePhyID is 0
setP()**
Jan  
NIC Driver:scan phy address**

1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (noPhyID is 0
ne) kernel: 
Jan  1 00:00:31 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: PhyID is 0
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: NIC
NIC Driver:scan phy address**

 Driver:scan phy address**
Jan  1 00:00:31 (noPhyID is 0
ne) kernel: 
Jan  1 00:00:31 (
NIC Driver:scan phy address**

none) kernel: PhyID is 0
Jan  1 00:00:31 (nonePhyID is 0
) kernel: 
Jan  1 00:00:31 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: PhyID is 0
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: PhyID is 0

NIC Driver:scan phy address**

Jan  1 00:00:31 (none) kernel: PhyID is 0

Jan  1 00:00:
NIC Driver:scan phy address**

31 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: PhyID is 0
Jan  1 00:00:31 (none) kernel: 
PhyID is 000:31 (none) kernel: NIC Driver:scan phy address**

Jan  1 00:00:31
NIC Driver:scan phy address**

 (none) kernel: 
Jan  1 00:00:31 (none) kernelPhyID is 0
: PhyID is 0
J
NIC Driver:scan phy address**

an  1 00:00:31 (none) kernel: 
Jan  1 00:00:31PhyID is 0
 (none) kernel: 
NIC Driver:scan phy address**

NIC Driver:scan phy address**
PhyID is 0
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: PhyID is 0
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: 
NIC Driver:scan phy address**

PhyID is 0
Jan  1 00:00:31 (noPhyID is 0
ne) kernel: 
J
NIC Driver:scan phy address**

an  1 00:00:31 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: PhyID is 0
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: PhyID is 0
Jan  1 00:00:31 (none) kernel: 
JanPhyID is 0
  1 00:00:31 (no
NIC Driver:scan phy address**

ne) kernel: NIC Driver:scan phy PhyID is 0
address**
Jan 
NIC Driver:scan phy address**

 1 00:00:31 (nonPhyID is 0
e) kernel: 
Ja
NIC Driver:scan phy address**

n  1 00:00:31 (none) kernel: PhyID is 0
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: PhyID is 0
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: PhyID is 0
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none)PhyID is 0
 kernel: NIC Dri
NIC Driver:scan phy address**

ver:scan phy address**
Jan  1 00:00:31 (none) PhyID is 0
kernel: 
Jan  
NIC Driver:scan phy address**

1 00:00:31 (nonePhyID is 0
) kernel: PhyID is 0
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:31
NIC Driver:scan phy address**

PhyID is 0

NIC Driver:scan phy address**

 (none) kernel: 
Jan  1 00:00:31 (none) kernel: PhyID is 0
Jan PhyID is 0
 1 00:00:31 (non
NIC Driver:scan phy address**

e) kernel: 
JaPhyID is 0
n  1 00:00:31 (none) kernel: NIC
NIC Driver:scan phy address**

 Driver:scan phyPhyID is 0

NIC Driver:scan phy address**

 address**
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: PhyID is 0
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: PhyID is 0
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: PhyID is 0
Jan PhyID is 0
 1 00:00:31 (non
NIC Driver:scan phy address**

e) kernel: 
JaPhyID is 0
n  1 00:00:31 (n
NIC Driver:scan phy address**

one) kernel: NIC Driver:scan phy address**
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: PhyID is 0
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: NIC Driver:scan phy PhyID is 0
address**
Jan 
NIC Driver:scan phy address**

 1 00:00:31 (none) kernel: 
JaPhyID is 0
n  1 00:00:31 (none) kernel: PhyID is 0
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: PhyID is 0
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: PhyID is 0
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: NIC Dri
NIC Driver:scan phy address**

ver:scan phy address**
Jan  1 PhyID is 0
00:00:31 (none) 
NIC Driver:scan phy address**

kernel: 
Jan  1 00:00:31 (none) kernel: PhyID is 0
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: PhyID iPhyID is 0
s 0
Jan  1 00:
NIC Driver:scan phy address**

00:31 (none) kernel: 
Jan  1 0PhyID is 0
0:00:31 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:31 (none) kernel: 
Jan  1 00:00:31 (none) kernel: PhyID is 0
Jan  1 00:00:32 (none) kernel: 
Jan  1 00:00:32 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:32 (none) kernel: 
Jan  1 00:00:32 (none) kernel: PhyID is 0
Jan  1 00:00:32 (none) kernel: 
Jan  1 00:00:32 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:32 (none) kernel: 
Jan  1 00:00:32 (none) kernel: PhyID is 0
NIC Driver:scan phy address**


Jan  1 00:00:32 (none) kernel: PhyID is 0

Jan  1 00:00:32 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:32 (none) kernel: 
Jan  1 00:00:32 (none) kernel: PhyID is 0

NIC Driver:scan phy address**

Jan  1 00:00:32 (none) kernel: PhyID is 0

Jan  1 00:00:
NIC Driver:scan phy address**

32 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:32 (none) kernel: 
Jan  1 00:00PhyID is 0
:32 (none) kerne
NIC Driver:scan phy address**

l: PhyID is 0
Jan  1 00:00:32 (none) kernel: 
Jan  1 00:00:32 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:32 (none) kernel: 
Jan  1 00:00:32 (none) kernel: PhyID is 0
Jan  1 00:00:32 (none) kernel: 
Jan  1 00:00:32 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:32 (none) kernel: 
PhyID is 0
Jan  1 00:00:32Start Auto-Negiation process ...
 (none) kernel: PhyID is 0
Jan  1 00:00:32
Wait for auto-negotiation complete... (none) kernel: Start Auto-NegiaPhyID is 0
tion process ...
Jan  1 00:00:32 (none) kernel: 
Jan  1 00:00:32 (none) kernel: Wait for auto-negotiation complete...PhyID is 0
umount: cannot umount /mnt/scratchpad: Invalid argument
umount: cannot umount /mnt/rawscratch: Invalid argument
Scratchpad is >= 60MB
mkdosfs 2.11 (12 Mar 2005)
ln: /mmc1/scrtch.img: File exists
umount: cannot umount /tmp/masmount: Invalid argument
/dev/loop0: 0 /mnt/rawscratch/scrtch.img
losetup: : No such device or address
Bootable image
sector_start*-63-*
Start Sector=63
Sector Size=512
mount offset=32256
losetup: : No such device or address
mount success!!!
ResetPhyChip Failed

Wait for auto-negotiation complete...PhyID is 0
Jan  1 00:00:34 (none) kernel: ResetPhyChip Failed
Jan  1 00:00:34 (none) kernel: 
Jan  1 00:00:34 (none) kernel: Wait for auto-negotiation complete...PhyID is 0
WARNING: can't open config file: /tmp/cbftemp/iDrac_1_5_4/0/nitrogen_src/tools/arm-wpcm450-linux-gnu/ssl/openssl.cnf
WARNING: can't open config file: /tmp/cbftemp/iDrac_1_5_4/0/nitrogen_src/tools/arm-wpcm450-linux-gnu/ssl/openssl.cnf
ResetPhyChip Failed
eth0 is OPENED
Jan  1 00:00:36 (none) kernel: ResetPhyChip Failed
Jan  1 00:00:36 (none) kernel: eth0 is OPENED
Jan  1 00:00:36 (none) kernel: ADDRCONF(NETDEV_UP): eth0: link is not ready
Bringing up interfaces for mode 1

NIC Driver: ResetP()**

Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver: ResetP()**
Jan  
NIC Driver:scan phy address**

1 00:00:36 (none) kernel: 
JanPhyID is 0
  1 00:00:36 (no
NIC Driver:scan phy address**

ne) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: PhyID is 0
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (nPhyID is 0
one) kernel: NIC
NIC Driver:scan phy address**

 Driver:scan phy address**
JanPhyID is 0
  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: PhyID is 0
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: PhyID is 0

NIC Driver:scan phy address**

Jan  1 00:00:36 (none) kernel: PhyID is 0

Jan  1 00:00:
NIC Driver:scan phy address**

36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: PhyID is 0
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none) kernel: 
PhyID is 0
Jan  1 00:00:36
NIC Driver:scan phy address**

 (none) kernel: PhyID is 0
JanPhyID is 0
  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: PhyID is 0

NIC Driver:scan phy address**

Jan  1 00:00:36 (none) kernel: PhyID is 0

Jan  1 00:00:
NIC Driver:scan phy address**

36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: PhyID is 0
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scanPhyID is 0
 phy address**
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: PhyID is 0

NIC Driver:scan phy address**

Jan  1 00:00:36 (none) kernel: PhyID is 0

Jan  1 00:00:
NIC Driver:scan phy address**

36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00PhyID is 0
:36 (none) kerne
NIC Driver:scan phy address**

l: PhyID is 0
Jan  1 00:00:36 PhyID is 0
(none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:
NIC Driver:scan phy address**

36 (none) kernel: PhyID is 0
JPhyID is 0
an  1 00:00:36 (
NIC Driver:scan phy address**

none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 PhyID is 0
(none) kernel: 
NIC Driver:scan phy address**


Jan  1 00:00:36 (none) kernel:PhyID is 0
 PhyID is 0
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (
NIC Driver:scan phy address**

none) kernel: 
Jan  1 00:00:36PhyID is 0
 (none) kernel: 
NIC Driver:scan phy address**

PhyID is 0
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: PhyID is 0
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: PhyID is 0
Jan  1 00:00:36 (nonePhyID is 0
) kernel: 
Jan
NIC Driver:scan phy address**

  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: PhyPhyID is 0
ID is 0
Jan  1 00:00:36 (none)
NIC Driver:scan phy address**

 kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (nonePhyID is 0
) kernel: 
Jan  1 00:00:36 (no
NIC Driver:scan phy address**

ne) kernel: PhyID is 0
Jan  1 PhyID is 0
00:00:36 (none) 
NIC Driver:scan phy address**

kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none)PhyID is 0
 kernel: 
Jan 
NIC Driver:scan phy address**

 1 00:00:36 (none) kernel: PhyIDPhyID is 0
 is 0
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none) 
NIC Driver:scan phy address**

kernel: 
Jan  1 00:00:36 (nonePhyID is 0
) kernel: PhyID 
NIC Driver:scan phy address**

is 0
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: PhyID is 0
Jan  1 00:00:36 (none) kernel: 
Jan  1 0PhyID is 0
0:00:36 (none) k
NIC Driver:scan phy address**

ernel: NIC Driver:scan phy address**
Jan  1 00PhyID is 0
:00:36 (none) ke
NIC Driver:scan phy address**

rnel: 
Jan  1 00:00:36 (none) PhyID is 0
kernel: PhyID is 0
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy addres
NIC Driver:scan phy address**

s**
Jan  1 00:00:36 (none) kerPhyID is 0
nel: 
Jan  1 0
NIC Driver:scan phy address**

0:00:36 (none) kernel: PhyID is 0
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:PhyID is 0
scan phy address
NIC Driver:scan phy address**

**
Jan  1 00:00:36 (none) kernPhyID is 0
el: 
Jan  1 00:00:36 (none) kernel: PhyID is 0
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kern
NIC Driver:scan phy address**

el: NIC Driver:scan phy address*PhyID is 0
*
Jan  1 00:00
NIC Driver:scan phy address**

:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: PhyID is 0
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernPhyID is 0
el: PhyID is 0
NIC Driver:scan phy address**


Jan  1 00:00:36 (none) kernel: PhyID is 0

Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kerne 
 Scan all package: The package id is 0 
l: PhyID is 0
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: PhyID is 0
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan NCSI Request command no. is 0x5 
 phy address**
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: PhyID is 0
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: PhyID is 0
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:36 (none) kernel: 
Jan  1 00:00:36 (none) kernel: PhyID is 0
Jan  1 00:00:37 (none) kernel: 
Jan  1 00:00:37 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:37 (none) kernel: 
Jan  1 00:00:37 (<4>NCSI Response Reason Code: INTERFACE_INIT_REQUIRED!! 
none) kernel: PhyID is 0
Jan  1 00:00:37 (none) kernel: 
Jan  1 00:00:37 (none) kernel: NIC Driver:scan phy address**
Jan  1 00:00:37 (none) kernel: 
Jan  1 00:00:37 (none) kernel: PhyID is 0
Jan  1 00:00:37 (none) kernel:  
Jan  1 00:00:37 (none) kernel:  Scan all package: The package id is 0 
Jan  1 00:00:37 (none) kernel: NCSI Request command no. is 0x5 
Jan  1 00:00:37 (none) kernel:  <4>NCSI Response Reason Code: INTERFACE_INIT_REQUIRED!! 
NCSI Request command no. is 0x5 
 Jan  1 00:00:37 (none) kernel: NCSI Request command no. is 0x5 
<4>NCSI Response Reason Code: INTERFACE_INIT_REQUIRED!! 
Jan  1 00:00:37 (none) kernel:  <4>NCSI Response Reason Code: INTERFACE_INIT_REQUIRED!! 
WARNING: can't open config file: /tmp/cbftemp/iDrac_1_5_4/0/nitrogen_src/tools/arm-wpcm450-linux-gnu/ssl/openssl.cnf
 
 Scan all package: The package id is 1 
Jan  1 00:00:37 (none) kernel:  
Jan  1 00:00:37 (none) kernel:  Scan all package: The package id is 1 
NCSI: Second package Exist! 

Jan  1 00:00:37 (none) kernel: NCSI: Second package Exist! 
Jan  1 00:00:37 (none) kernel: 
NCSI Request command no. is 0x5 
 Jan  1 00:00:38 (none) kernel: NCSI Request command no. is 0x5 
<4>NCSI Response Reason Code: INTERFACE_INIT_REQUIRED!! 
Jan  1 00:00:38 (none) kernel:  <4>NCSI Response Reason Code: INTERFACE_INIT_REQUIRED!! 
NCSI Request command no. is 0x5 
 Jan  1 00:00:38 (none) kernel: NCSI Request command no. is 0x5 
<4>NCSI Response Reason Code: INTERFACE_INIT_REQUIRED!! 
Jan  1 00:00:38 (none) kernel:  <4>NCSI Response Reason Code: INTERFACE_INIT_REQUIRED!! 
eth1 is OPENED
Jan  1 00:00:38 (none) kernel: eth1 is OPENED
Jan  1 00:00:38 (none) kernel: ADDRCONF(NETDEV_UP): bond0: link is not ready
Illegal operation: The specified slave interface 'eth2' is not a slave
Master 'bond0', Slave 'eth2': Error: Release failed
Illegal operation: The specified slave interface 'eth3' is not a slave
Master 'bond0', Slave 'eth3': Error: Release failed
Illegal operation: The specified slave interface 'eth4' is not a slave
Master 'bond0', Slave 'eth4': Error: Release failed
Illegal operation: The specified slave interface 'eth5' is not a slave
Master 'bond0', Slave 'eth5': Error: Release failed
Jan  1 00:00:39 (none) kernel: bonding: bond0: enslaving eth2 as a backup interface with a down link.
Jan  1 00:00:39 (none) kernel: ADDRCONF(NETDEV_UP): bond0: link is not ready
Setting network MTU to 1500...
Setting host name to 'idrac-1HR805J'...
Setting DOMAIN_NAME to ""...
Creating resolv.conf...
umount: cannot umount /tmp/masmount: Invalid argument
/dev/loop0: 0 /mnt/rawscratch/scrtch.img
losetup: : No such device or address
Starting DHCPv4 client...
Setting IPv4 address to '0.0.0.0'
IPv6 disabled
Bootable image
udhcpc (v1.8.2) started
DHCPv4 script:
  Command     : deconfig
  Interface   : bond0
  IP Address  : 
  Subnet Mask : 
  Routers     : 
  DNS Servers : 
  Hostname    : 
  Domain      : 
Reading committed configuration...
deconfig command
Configuration command line: iDRAC inet dhcp_renew add 0.0.0.0 netmask 0.0.0.0 route 0.0.0.0 dns1 0.0.0.0 dns2 0.0.0.0
add command
Store IPv4 '0.0.0.0'
== Requested Network Changes =============
IPv4 DNS Server 1 -> '0.0.0.0'
IPv4 DNS Server 2 -> '0.0.0.0'
-- Interface #0 --------------------
Name ----------------> 'eth0'
DHCPv4 Enabled ------> LAN_TRUE
IPv4 Address --------> '0.0.0.0'
IPv4 Net Mask -------> '0.0.0.0'
IPv4 Gateway --------> '0.0.0.0'
==========================================
aim_function_execute() returned success...
EventCallback() - nEventType:3 szEvent: event_netchange_cfg_request nSize:1848
EventCallback() - nEventType:3 szEvent: event_netchange_active nSize:1848
Ignored.
EventCallback() - nEventType:3 szEvent: event_netchange_commit nSize:1848
EventCallback() - nEventType:3 szEvent: event_netchange_start nSize:0
avctifconfig - Now waiting for EVENT_NETCHANGE_ACTIVE.
sector_start*-63-*
Start Sector=63
Sector Size=512
mount offset=32256
losetup: : No such device or address
#########################################################
# NETWORK CONFIG SCRIPT END
#########################################################
EventCallback() - nEventType:3 szEvent: event_netchange_active nSize:1848
avctifconfig - Our changes should now be active.
mount success!!!
Waited for 1 seconds.
Sending discover...
umount: cannot umount /tmp/masmount: Invalid argument
/dev/loop0: 0 /mnt/rawscratch/scrtch.img
losetup: : No such device or address
Bootable image
sector_start*-63-*
Start Sector=63
Sector Size=512
mount offset=32256
losetup: : No such device or address
mount success!!!
umount: cannot umount /tmp/masmount: Invalid argument
/dev/loop0: 0 /mnt/rawscratch/scrtch.img
losetup: : No such device or address
Bootable image
Sending discover...
sector_start*-63-*
Start Sector=63
Sector Size=512
mount offset=32256
losetup: : No such device or address
mount success!!!
Copying ConfigDB to /tmp
umount: cannot umount /tmp/masmount: Invalid argument
/dev/loop0: 0 /mnt/rawscratch/scrtch.img
losetup: : No such device or address
Bootable image
sector_start*-63-*
Start Sector=63
Sector Size=512
mount offset=32256
losetup: : No such device or address
mount success!!!
Sending discover...
umount: cannot umount /tmp/masmount: Invalid argument
/dev/loop0: 0 /mnt/rawscratch/scrtch.img
losetup: : No such device or address
Bootable image
sector_start*-63-*
Start Sector=63
Sector Size=512
mount offset=32256
losetup: : No such device or address
mount success!!!
umount: cannot umount /tmp/masmount: Invalid argument
/dev/loop0: 0 /mnt/rawscratch/scrtch.img
losetup: : No such device or address
Bootable image
sector_start*-63-*
Start Sector=63
Sector Size=512
mount offset=32256
losetup: : No such device or address
mount success!!!
DHCPv4 script:
  Command     : leasefail
  Interface   : bond0
  IP Address  : 
  Subnet Mask : 
  Routers     : 
  DNS Servers : 
  Hostname    : 
  Domain      : 
Reading committed configuration...
umount: cannot umount /tmp/masmount: Invalid argument
/dev/loop0: 0 /mnt/rawscratch/scrtch.img
losetup: : No such device or address
Non bootable image
sector_start*-63-*
Start Sector=63
Sector Size=512
mount offset=32256
losetup: : No such device or address
mount success!!!
lrwxrwxrwx    1 root     root           21 Jan  1 00:00 /mmc1/mas023.img -> /flash/data1//lcl.img
Jan  1 00:00:58 (none) syslogd 1.4.2: restart.
Registering GetRemovableStorageSupport 
Configuration Preserved
/etc/sysapps_script/S_7601_dataserver.sh: line 29: kill: (1217) - No such process
Killed
Killed
/etc/sysapps_script/S_7600_appweb.sh: line 222: kill: (1285) - No such process
/etc/sysapps_script/S_7600_appweb.sh: line 223: kill: (1289) - No such process
/etc/sysapps_script/S_7600_appweb.sh: line 224: kill: (1293) - No such process
/etc/sysapps_script/S_7600_appweb.sh: line 225: kill: (1297) - No such process
/etc/sysapps_script/S_7600_appweb.sh: line 226: kill: (1302) - No such process
/etc/sysapps_script/S_7600_appweb.sh: line 227: kill: (1306) - No such process
Creating config file.
APPWEBDATE=180621134733
appweb.conf being loaded from: /etc/appweb/appweb.conf
Starting Network Interface Plugging Daemon: eth0Jan  1 00:01:15 (none) kernel: DEV: registering device: ID = 'vcs1'
Jan  1 00:01:15 (none) kernel: DEV: registering device: ID = 'vcsa1'
Jan  1 00:01:15 (none) kernel: DEV: Unregistering device. ID = 'vcs1'
Jan  1 00:01:15 (none) kernel: device_create_release called for vcs1
Jan  1 00:01:15 (none) kernel: DEV: Unregistering device. ID = 'vcsa1'
Jan  1 00:01:15 (none) kernel: device_create_release called for vcsa1
 bond0.
Jan  1 00:01:15 (none) kernel: DEV: registering device: ID = 'vcs1'
Jan  1 00:01:15 (none) kernel: DEV: registering device: ID = 'vcsa1'
Jan  1 00:01:15 (none) kernel: DEV: Unregistering device. ID = 'vcs1'
Jan  1 00:01:15 (none) kernel: device_create_release called for vcs1
Jan  1 00:01:15 (none) kernel: DEV: Unregistering device. ID = 'vcsa1'
Jan  1 00:01:15 (none) kernel: device_create_release called for vcsa1
Found 11 Applications to Monitor
LCL not mounted creating /tmp/LCL mount...
umount: cannot umount /tmp/LCL: Invalid argument
Bootable image
sector_start*-32-*
Start Sector=32
Sector Size=512
mount offset=16384
losetup: : No such device or address
mount success!!!
/dev/loop2 on /tmp/LCL type vfat (rw,fmask=0022,dmask=0022,codepage=cp437,iocharset=cp437,shortname=mixed)
error 1
jobstore.xml exists already
config.xml exists already
Starting jscheduler ---
Started jscheduler
Starting Data Manager ---
Started Data Manager
 System Id = 236 and 566 
***** iDRAC fully initialized flag is set ******
version is fine
umount: cannot umount /mnt/tmp: Invalid argument
/dev/loop0: 0 /mnt/rawscratch/scrtch.img
losetup: : No such device or address
Bootable image
sector_start*-63-*
Start Sector=63
Sector Size=512
mount offset=32256
losetup: : No such device or address
mount success!!!
Jan  1 00:01:32 (none) exiting on signal 15
idrac_discovery[1506]: 1970 Discovery and Handshake disabled.

RACLOG: Discovery and Handshake disabled.
Jan  1 00:01:36 idrac-1HR805J syslogd 1.4.2: restart.
Jan  1 00:01:36 idrac-1HR805J kernel: klogd 1.4.2, log source = /proc/kmsg started.
Jan  1 00:01:36 idrac-1HR805J kernel: Cannot find map file.
Jan  1 00:01:36 idrac-1HR805J kernel: No module symbols loaded - kernel modules not enabled. 
Jan  1 00:01:36 idrac-1HR805J kernel: cannot find any symbols, turning off symbol lookups 

Please press Enter to activate this console. 
starting pid 1567, tty '': '/sbin/getty'

[WPCM450 ~]$ id
uid=0(root) gid=0(root)
[WPCM450 ~]$
```

</details>