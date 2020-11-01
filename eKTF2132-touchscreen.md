The ELAN eKTF2132 touchscreen controller is found in the [Kobo Aura](Kobo-Aura). It works similarly to the eKTF2127, which is already supported by a [mainline linux driver](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/input/touchscreen/ektf2127.c).

The main difference is that the eKTF2132 sends a packet with opcode 0x5a instead of 0x5d when a touch event occurs.

## References

- [mainline driver for eKTF2127](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/input/touchscreen/ektf2127.c)
- [downstream driver for eKTF2132](https://github.com/neuschaefer/linux/blob/vendor/kobo-aura/drivers/input/touchscreen/elan_touch_i2c.c)



## Report packet 0x5a

TODO