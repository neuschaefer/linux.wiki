<img alt="photo of the device" src="https://www.digitalzimmer.de/wp-content/uploads/2016/08/QIVICON-Home-Base-2-672x372.jpg" width="30%" align="right"/>

The QIVICON Home Base 2 was sold by Telekom in Germany, and developed by Huawei.

(_Photo from [digitalzimmer.de](https://www.digitalzimmer.de/artikel/news/qivicon-home-base-2-sonos/)_)


## Internals

<img alt="bottom of PCB photo" src="QIVICON-Home-Base-2-bottom.jpg" width="30%" align="right"/>
<img alt="top of PCB photo" src="QIVICON-Home-Base-2-top.jpg" width="30%" align="right"/>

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

<img alt="close-up of SoC, with pin numbers" src="QIVICON-Home-Base-2-soc.jpg" width="50%" align="right"/>

The SD5650T V110 comes in a LQFP256 package.

- Pin 10/11: ??
- Pin 13/14, 16/17: Ethernet (two diffpairs)
- Pin 93/94: some kind of signal @ 3.3V, 12 MHz sample rate, continually transmitting
- Pin 177/178: USB?


## Future research

- Reading the NAND flash
- Patching the bootloader to use the UART that is currently connected to the Homematic module
- How is the Ethernet port connected?


## References

- [Linux tree obtained by GPL request](https://github.com/neuschaefer/linux/tree/vendor/telekom-homebase2)
- [Teardown of a different SD5650 device](https://www.edntaiwan.com/teardown-router/)
- [wikidevi page for huawei/hisilicon](https://wikidevi.wi-cat.ru/HiSilicon)
