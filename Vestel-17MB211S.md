The Vestel 17MB211S is a Television mainboard from the ODM Vestel. It is used in many televisions.

- SoC: [Novatek NT72563MBG-GA](./Novatek-NT72563)
- NOR flash: Winbond [25Q16JVSIQ](https://www.winbond.com/resource-files/w25q16jv%20spi%20revd%2008122016.pdf) (2 MiB)
- NAND flash: Micron 29F4G08ABAEA (512 MiB)

![Photo of the 17MB221 board](https://1.bp.blogspot.com/-brcb9c-Biwg/X5GDHtMvpqI/AAAAAAABHzs/nD_B68X8A3USZZE3jRTpDhYTUXxjE6hZwCLcBGAsYHQ/s1200/17MB211_DCE.jpg)
_(Board photo courtesy of [Master Electronics Repair](https://masterelectronicsrepair.blogspot.com/search?q=17MB211) ©2010 Frank Sharp. Note that the 17MB221 variant is shown, which has a SCART connector instead of a row of three cinch connectors)_


## Board details

A service manual is available [at electronica-pt.com](https://www.electronica-pt.com/esquema/func-fileinfo/73890/), schematics can be downloaded [from ElektroTanya](https://elektrotanya.com/vestel_17mb211-r3_sch.pdf/download.html).

- After adding two resistors, `RX_STBY` and `TX_STBY` can be accessed on pins
  10 and 12 of the (hidden) SCART connector footprint.
- These signals are connected to pins `STBC_UART_1_RX` and `STBC_UART_1_TX` of
  the Novatek SoC.
- Code and data in SPI flash can be changed, there is no verification.

![placement of UART pins](Vestel-mb211s-uart-annotated.jpg)


## Building a SCART debug cable (17MB211 only)

- Take a 3.3V serial adapter
- Take a [SCART cable](https://pinouts.ru/Audio-Video-Hardware/Scart_pinout.shtml)
- Connect a ground signal - pin 4,5,9,13,14,17,18, or 21 (shield) - to the serial adapter's ground
- Connect pin 12 (`TX_STBY`) to the serial adapter's RX line
- Connect pin 10 (`RX_STBY`) to the serial adapter's TX line