The Tolino Shine was the first Tolino. It is similar to the Kobo Aura, except
for the touch-related parts, which are like in other IR touch based Tolinos.

## See also

- [Booting a Tolino Shine from SD](Booting-a-Tolino-Shine-from-SD)


## Hardware details

- Board model: E606E0 (hwconfig: 30)
- i.MX507 (MCIMX507CVM8B)
- ED060XG1 panel
- internal µSD card
- TI PMIC for eInk ([TPS65185](https://www.ti.com/product/TPS65185))
- [MSP430 embedded controller](Netronix-MSP430-embedded-controller)
- CyberTan WC121 SDIO Wifi ([BCM43362](https://www.cypress.com/products/wi-fi))
- zForce touch IC
- Mystery MSP430 (430 V325 J 3AI)
- external µSD slot
- frontlight


## TODO list

### MSP430 EC

- [x] [I2C setup in general](https://github.com/neuschaefer/u-boot/blob/vendor/tolino-shine/board/freescale/mx50_rdp/mx50_rdp.c#L300)
- [x] [I2C](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_rdp.c#L2418)/[IRQ](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_ntx_io.c#L51)
- [ ] PWM
- [x] RTC
- [ ] battery monitoring


### Touch (zForce)

- [x] I2C: [i2c1:0x50](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_rdp.c#L2160)
- [x] IRQ: [GPIO5[15]](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_rdp.c#L165)
- [x] RST: [GPIO5[26]](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/drivers/input/touchscreen/zforce_i2c.c#L74)


### GPIO buttons

U-boot configures the KEYPAD controller, but the kernel uses the GPIOs to scan
the buttons.

- [ ] basic keypad configuration in the kernel: [A](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_rdp.c#L391), [B](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/plat-mxc/include/mach/iomux-mx50.h#L852), [C](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/plat-mxc/include/mach/iomux-mx50.h#L64)
- [ ] [GPIO-based button setup](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_ntx_io.c#L2986), [GPIO numbers](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_ntx_io.c#L73), [IOMUX setup](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_ntx_io.c#L2553) ([macro](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/plat-mxc/include/mach/iomux-mx50.h#L240) [definitions](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/plat-mxc/include/mach/iomux-mx50.h#L64))
- [ ] [column signals?](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_ntx_io.c#L2553)
- [ ] [power button (it's actually a slider)](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_ntx_io.c#L2192), [IOMUX](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/plat-mxc/include/mach/iomux-mx50.h#L114)
- [ ] keypad configuration [in u-boot](https://github.com/neuschaefer/u-boot/blob/vendor/tolino-shine/board/freescale/mx50_rdp/mx50_rdp.c#L2056)


### LEDs

This board has no indicator LEDs. (There is a footprint for LED1, but it's
unpopulated.)


### MMC

- [x] [SD2_CD](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_ntx_io.c#L52)
- [ ] [general](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_rdp.c#L3703) [setup](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_rdp.c#L2559)
- [x] IOMUX for external/internal SD: [setup](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_ntx_io.c#L2377), [values for SD2](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/plat-mxc/include/mach/iomux-mx50.h#L399), [values for SD1](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/plat-mxc/include/mach/iomux-mx50.h#L327), [`MX50_SD_DSM_PAD_CTRL`](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/plat-mxc/include/mach/iomux-mx50.h#L37)
- [x] IOMUX for WiFi: [setup](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_ntx_io.c#L508), [macros for SD3](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/plat-mxc/include/mach/iomux-mx50.h#L518), [pad values](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/plat-mxc/include/mach/iomux-mx50.h#L44)
- [x] WiFi [power/reset](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_ntx_io.c#L47)


### Frontlight

- [ ] [TABLE1](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_ntx_io.c#L1153) (hwconfig indicates TABLE0, but there's a [special case](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_ntx_io.c#L1230) for this board, to select TABLE1); [beware the 330](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_ntx_io.c#L1174)
- [ ] GPIOs: [FL_EN](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_ntx_io.c#L68) (active low), [FL_R_EN](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/arch/arm/mach-mx5/mx50_ntx_io.c#L69) (active high)


### TPS65185/EPDC

- [ ] TPS65185 [GPIOs](https://github.com/neuschaefer/linux/blob/vendor/tolino-shine/drivers/video/mxc/lk_tps65185.c#L103)
