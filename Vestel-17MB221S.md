The Vestel 17MB211S is a Television mainboard from the ODM Vestel. It is used in many televisions.

- SoC: [Novatek](https://www.novatek.com.tw/) NT72563MBG-GA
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

![placement of UART pins](Vestel-mb211s-uart-annotated.jpg)


## The SoC (NT7256)

- The STBC is 8051
- Judging from messages in NOR flash, the main CPU is MIPS
- There is no MIPS or ARM code in NOR flash, suggesting that the main CPU boots
  directly from NAND flash


```
NO
SPI ID:0xEF4015

SPI type:0x01
Spi Su2:0x02
Read back data from SPI....
P:0000
B:10
sysidx:0001
Pwr on:01

RstCode:00000000

PowerOnEvent: 0x02
```

Code and data in SPI flash can be changed, there is no verification.
