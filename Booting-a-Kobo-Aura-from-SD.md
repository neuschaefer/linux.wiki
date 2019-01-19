**WARNING**: THIS DOESN'T WORK, BECAUSE I LOOKED AT THE WRONG U-BOOT FORK.

- Connect wires and a UART to the serial port near the i.MX SoC (marked TX/RX/GND).
- Make sure the u-boot shell can be entered. This may require changing the
  `bootdelay` variable in the u-boot environment
- To enter the u-boot shell, hold a key (space, for example) while booting the
  machine. You can now run u-boot commands:

```
eBR-1A # printenv
bootdelay=1
baudrate=115200
loadaddr=0x70800000
uboot=u-boot.bin
kernel=uImage
bootargs_base=setenv bootargs console=ttymxc0,115200 rootwait rw no_console_suspend lpj=3997696
bootargs_mmc=setenv bootargs ${bootargs}
bootcmd_mmc=run bootargs_base bootargs_mmc;load_ntxkernel; bootm
bootargs_SD=setenv bootargs ${bootargs}
bootcmd_SD=run bootargs_base bootargs_SD;load_ntxkernel; bootm
bootargs_recovery=setenv bootargs ${bootargs}
bootcmd_recovery=run bootargs_base bootargs_recovery;load_ntxkernel; bootm
bootcmd=run bootcmd_mmc
KRN_SDNUM_SD=1
KRN_SDNUM_Recovery=0
verify=no
stdin=serial
stdout=serial
stderr=serial

Environment size: 616/131068 bytes
```

- Beware that the system locks up after about 16 seconds in the u-boot shell,
  probably due to an expiring watchdog.
- In u-boot, set [`KRN_SDNUM_Recovery`] to 1, to load the recovery kernel and
  rootfs from the micro-SD card:

```
eBR-1A # setenv KRN_SDNUM_Recovery 1
eBR-1A # saveenv
Saving Environment to MMC...
Writing to MMC(2)... done
```

- Prepare a micro-SD card by writing a kernel in uImage format at offset
  `0x100000` (1MiB), and plug it into the device. To avoid overwriting other stuff,
  do not write further than offset `0x5ffff0` on the card. This leaves a little
  less than 5 MiB of space for the kernel.

  Warning: Do not boot the actual recovery system from the SD card, if you have
  a broken display, as it will throw you into the initial setup screen the next
  time you boot normally.
- Boot into recovery mode by holding the frontlight button while sliding the
  power button. The kernel on the SD card should now be loaded.


## Tips

- If you're using the serial console and find that the machine suspends all the
  time, plug it into a USB host. This will suppress suspending.
- If you want to repartition the external SD card, you should keep some offsets
  in mind:

 start      | end+1      | description
------------|------------|-------------
`0x00000200`|`0x00100000`| u-boot
`0x00100000`|`0x00400000`| kernel ([size according to u-boot sources](https://github.com/yochy4671/kobohack-j/blob/22034a94429abeba9264ab4b5ee789c63fb065dd/u-boot/board/freescale/mx50_rdp/ntx_comm.c#L19))
`0x00700000`| ???        | waveform ([according to u-boot sources](https://github.com/yochy4671/kobohack-j/blob/22034a94429abeba9264ab4b5ee789c63fb065dd/u-boot/board/freescale/mx50_rdp/ntx_comm.c#L17))
`0x00900000`| ???        | logo ([according to u-boot sources](https://github.com/yochy4671/kobohack-j/blob/22034a94429abeba9264ab4b5ee789c63fb065dd/u-boot/board/freescale/mx50_rdp/ntx_comm.c#L16))
`0x00f00000`| ???        | system file system


[`KRN_SDNUM_Recovery`]: https://github.com/yochy4671/kobohack-j/blob/22034a94429abeba9264ab4b5ee789c63fb065dd/u-boot/board/freescale/mx50_rdp/ntx_comm.c
