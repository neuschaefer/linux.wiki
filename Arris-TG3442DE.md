The Vodafone TG3442DE (Hardware version MP3) is Vodafone's version of the
Arris Touchstone TG3442 DOCSIS 3.1 gateway.


## Chips


- U1: [Lantiq FHCE2752](https://wikidevi.wi-cat.ru/Intel/Intel_Puma) SoC
- U2-U5: 2x [Micron MT41K256M16TW-107:P](https://www.micron.com/products/memory/dram-components/ddr3-sdram/part-catalog/part-detail/mt41k256m16tw-107-p) DDR3 SDRAM (1 GiB total)
- U6: PS8211-0 PHISON UT2019
- U18: [Toshiba TC58NVG2S0HBAI4](https://www.kioxia.com/content/dam/kioxia/newidr/productinfo/datasheet/202502/DST_TC58NVG2S0HBAI4-TDE_EN_31440.pdf) 512 MiB NAND flash
- U2400: Celeno CL2432 WiFi radio
- U5000: Celeno CL2440 WiFi radio
- U2001: MXL277
- U2015: MXL236
- U502: ZL88107 POTS interface
- U900: S0203L33 Ethernet switch


## Future research

- dump the flash (doing it via the eMMC interface is probably the easiest option)
- modify the flash
- install an SDCard socket
- GPL source request?
- document the boot chain


## References

- [Touchstone TG3442 product brief](https://www.gditechnology.com/portfolio/modems/arris-tg3442/tg3442-product-specifications.pdf)
- [Wi-Cat wiki page](https://wikidevi.wi-cat.ru/Arris_TG3442)
- [Lantiq WAV500 brief](https://web.archive.org/web/20221021233027if_/https://www.intel.la/content/dam/www/public/us/en/documents/product-briefs/xway-wi-fi-chipset-wav500-series-brief.pdf)
- [TG3442DE teardown](https://github.com/nox-x/TG3442DE-Teardown)
- ["about adding a static route to my docsis modem"](https://blog.danman.eu/about-adding-a-static-route-to-my-docsis-modem/)
- [git-imported kernel tree](https://github.com/neuschaefer/linux/commits/vendor/tg3442-intel-3.12.14/)
