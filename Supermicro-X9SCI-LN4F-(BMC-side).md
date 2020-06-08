The [Supermicro X9SCI-LN4F](https://www.supermicro.com/products/motherboard/Xeon/C202_C204/X9SCI-LN4F.cfm) server board features a Winbond/Nuvoton WPCM450 BMC and a 16 MiB flash for BMC firmware.

## UART

The BMC's UART is exposed on the right pad of R1247 (TX) and R1162 (RX):

![location of debug UART pads](wpcmuart.jpg)


## Resources

- [Thomas Krenn wiki](https://www.thomas-krenn.com/en/wiki/Nuvoton_WPCM450R_IPMI_Chip_with_AMI-Software)
- [bmcnonsense](https://github.com/Keno/bmcnonsense)
- [X8SIL-F explorations by devttys0](https://blog.devicenull.org/2014/06/06/x8sil-f-ipmi-serial-debug-port.html)
- [Knogle's page about Supermicro WPCM450 BMCs](https://github.com/Knogle/Supermicro-Nuvoton-WPCM450-IPMI)
