The QIVICON Home Base 2 was sold by Telekom in Germany, and developed by Huawei.

![photo of the device](https://www.digitalzimmer.de/wp-content/uploads/2016/08/QIVICON-Home-Base-2-672x372.jpg)

(_Photo from [digitalzimmer.de](https://www.digitalzimmer.de/artikel/news/qivicon-home-base-2-sonos/)_)


## Internals

Chips:

- HiSilicon SD5650T V110 SoC
- Silicon Labs EM3587
- RTL8192
- RTL8761
- Microchip/SMSC USB2514
- Winbond W25Q80 SPI flash
- Micron 29F4G NAND flash
- P24JPVSK
- HM-MOD-UART-AW-SH-2 module

![top of PCB photo](./QIVICON-Home-Base-2-top.jpg)
![bottom of PCB photo](./QIVICON-Home-Base-2-bottom.jpg)


### Pinout

The SD5650T V110 comes in a LQFP256 package.

![close-up of SoC, with pin numbers](./QIVICON-Home-Base-2-soc.jpg)

- Pin 10/11: ??
- Pin 13/14, 16/17: Ethernet (two diffpairs)
- Pin 93/94: some kind of signal @ 3.3V, 12 MHz sample rate, continually transmitting
- Pin 177/178: USB?


## References

- [Linux tree obtained by GPL request](https://github.com/neuschaefer/linux/tree/vendor/telekom-homebase2)
- [Teardown of a different SD5650 device](https://www.edntaiwan.com/teardown-router/)
- [wikidevi page for huawei/hisilicon](https://wikidevi.wi-cat.ru/HiSilicon)
