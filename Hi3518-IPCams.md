## FOSCAM FI9821W

- firmware can be extracted via the U-Boot shell
- UART is exposed on J4 (pin 2 = RX, pin 4 = TX)
- a new kernel can be booted via TFTP:
  - build zImage+dtb, copy to tftpd root
  - `tftp z; go 80008000`