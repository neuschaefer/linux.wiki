Note that in this file, _Kobo Aura_ refers to the original Kobo Aura, model
N514, rather than the newer Kobo Aura variants.

## See also

- [Booting a Kobo Aura from SD](Booting-a-Kobo-Aura-from-SD)
- [Kobo Aura uboot](Kobo-Aura-uboot)


## Hardware details

- model N514, board E606F0B (hwconfig: 35)
- i.MX507 (MCIMX507CVM1B)
- ED060XH3 panel
- eMMC
- TI PMIC for eInk ([TPS65185](https://www.ti.com/product/TPS65185))
- [MSP430 embedded controller](Netronix-MSP430-embedded-controller) (MSP430G2333)
- CyberTan WC121 SDIO Wifi ([BCM43362](https://www.cypress.com/products/wi-fi))
- ELAN eKTF2132 touch controller
- external µSD slot
- frontlight


## Software

Vendor kernel: [`linux-2.6.35.3.bz2`](https://github.com/kobolabs/Kobo-Reader/raw/master/hw/imx507-aura/linux-2.6.35.3.bz2) ([git](https://github.com/neuschaefer/linux/tree/vendor/kobo-aura))


## TODO list

Multiple E-Book reader vendors (Kobo, Tolino) buy their hardware design
and kernel from a common source: [Netronix](http://www.netronixinc.com/).

### hwconfig

The kernel from Netronix supports multiple devices at runtime, but not through
devicetree. Instead they use their own scheme based on a struct of parameters
in a GPT partition.

see `ntx_hwconfig.h`

- [ ] decoder script that can display all known hwconfig values given an MMC dump.

### MSP430 embedded controller / PMIC

- [x] version info at reg 0
- [x] `#define NEWMSP (msp_id == 0xe916)`
- [x] the [`powerkeep` feature](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/drivers/mxc/pmic/core/pmic_core_i2c.c#L652)
- [x] MFD/regmap interface
- [x] poweroff/reboot
- [x] PWM/frontlight
- [ ] [interrupts](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/arch/arm/mach-mx5/mx50_ntx_io.c#L2362)
- [x] RTC
- [ ] watchdog(?)
- [ ] battery handling logic

### GPIOs

- [ ] charger status (see [`ntx_charge_status`](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/arch/arm/mach-mx5/mx50_ntx_io.c#L1752))
- [x] TLE4913 [hall sensor](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/drivers/input/keyboard/tle4913_keypad.c)
- [x] status LEDs ([ON](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/arch/arm/mach-mx5/mx50_ntx_io.c#L1955), ACT does not work)
- [ ] Try driving the ON LED with PWM
- [x] [power key](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/arch/arm/mach-mx5/mx50_ntx_io.c#L2026)
- [x] [bypassed KPP](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/arch/arm/mach-mx5/mx50_ntx_io.c#L2336)

### Keypad Port (KPP)

Since there's only one button on the keypad matrix, it can be used directly, in
GPIO mode.

- [ ] Keypad DT node `fsl,imx21-kpp`. ([u-boot pad configuration](https://github.com/neuschaefer/u-boot/blob/vendor/kobo-aura/board/freescale/mx50_rdp/mx50_rdp.c#L2300))
- [ ] Buttons ([this table](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/arch/arm/mach-mx5/mx50_rdp.c#L914))

### MMC

- [x] IOMUX setup ([uboot](https://github.com/neuschaefer/u-boot/blob/vendor/kobo-aura/board/freescale/mx50_rdp/mx50_rdp.c#L1003), kernel: [SD/eMMC](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/arch/arm/mach-mx5/mx50_ntx_io.c#L2214)/[Wifi](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/arch/arm/mach-mx5/mx50_ntx_io.c#L634))
- [x] general settings like [maximum clock frequency and bus width](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/arch/arm/mach-mx5/mx50_rdp.c#L2194)
- [x] [card detect pin](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/arch/arm/mach-mx5/mx50_rdp.c#L2159)
- [x] [i.MX50 'PER' clock problem](https://lore.kernel.org/lkml/20190207225211.GA17552@latitude/) ([patch](https://lore.kernel.org/lkml/20190211164048.7841-1-j.neuschaefer@gmx.net/T/#u))
- [ ] [eMMC power management](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/arch/arm/mach-mx5/mx50_ntx_io.c#L2522) (doesn't seem to work)
- [x] Wifi [power/reset](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/arch/arm/mach-mx5/mx50_ntx_io.c#L671)
- [ ] Wifi [interrupt](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/arch/arm/mach-mx5/mx50_ntx_io.c#L2275) (doesn't seem to work)

### E Ink support

In the Kobo Aura, the E Ink display is driven by the EPDC controller in the
i.MX507 SoC and a TI TPS65185x "PMIC for E Ink® VizplexTM Enabled Electronic
Paper Display".

#### EPDC

- [ ] i.MX EPDC [IOMUX setup](https://github.com/neuschaefer/u-boot/blob/vendor/kobo-aura/board/freescale/mx50_rdp/mx50_rdp.c#L1260)
- [ ] i.MX EPDC driver
- [ ] E Ink panel modes
- [ ] runtime power management

#### TPS65185

- [ ] [I2C setup](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/drivers/video/mxc/mxc_epdc_fake_s1d13522.c#L459) (address 0x68)
- [ ] [GPIO](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/drivers/video/mxc/lk_tps65185.c#L95) [setup](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/drivers/video/mxc/lk_tps65185.c#L673)
- [ ] VIN power supply (connected to battery voltage via a GPIO-controlled regulator)
- [ ] MFD/regmap
- [ ] interrupts
- [ ] regulators
- [ ] VCOM kick-back voltage measurement
- [ ] temperature monitoring
- [ ] runtime power management


### Touch screen

HWConfig knows a number of different touch screen controllers. The Kobo Aura
uses the ektf2132.

- [x] I2C IOMUX setup ([uboot](https://github.com/neuschaefer/u-boot/blob/vendor/kobo-aura/board/freescale/mx50_rdp/mx50_rdp.c#L487))
- [ ] touch [interrupt/reset/power](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/arch/arm/mach-mx5/mx50_ntx_io.c#L2067)
- [ ] ektf2132; how similar to ektf2127 is it?

### Frontlight

- [ ] PWM (see MSP430)
- [ ] GPIOs ([FL_EN](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/arch/arm/mach-mx5/mx50_ntx_io.c#L2241), [FL_R_EN](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/arch/arm/mach-mx5/mx50_ntx_io.c#L1235))
- [ ] pwm-backlight devicetree binding with boost GPIO

### USB

- [x] device mode
- [ ] host mode
- [x] cable detection ([ACIN_PG](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/arch/arm/mach-mx5/mx50_ntx_io.c#L1969))
- [ ] mode detection ([ACIN_ID](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/arch/arm/mach-mx5/mx50_ntx_io.c#L46), doesn't seem to work)

### i.MX drivers

- [ ] i.MX50 power management support
- [ ] i.MX50 CPU frequency scaling
- [ ] i.MX50 temperature sensor (chapter 53 in the reference manual)
