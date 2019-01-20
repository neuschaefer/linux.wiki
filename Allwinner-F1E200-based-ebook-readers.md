- I found several of these generic e-book readers on eBay: <https://www.ebay.de/itm/E-Book-Reader-6-Tragbar-16GB-1400mAh-E-ink-E-paper-Buch-Black-Paperwhi/332790646489>
- Searching the internet for "CPU Processor E200" and "e-book", gave me some results with a part number, BK-6006, like this one: <https://www.amazon.com/ZY-Bk-6006-Book-Reader-Player/dp/B07KRBHWJP>
- BK-6006 pointed me to the [ODM's website](http://www.szalso.com/product_view_1033_267.html), where the device is shown with a few different brands, such as _Prestigio MultiReader PER3664_. The ODM, [Shenzhen ALSO Shuyuan Technology Co., Ltd.](http://szalso.com/) also has an [Alibaba shop](https://ouang.en.alibaba.com/).
- The [Prestigio homepage](http://www.prestigio.cz/catalogue/Archive_products/MultiReaders_-_Archive/MultiReader_3664#/product-specs?article=PER3664BC) lists a more comp
lete name for the CPU, _Allwinner E200_.
- The Allwinner E200 SoC is documented in more detail on <https://linux-sunxi.org/E200>.

This linux-sunxi.org has a short [datasheet](https://linux-sunxi.org/images/c/c0/F1E200_Datsheet_V1.pdf) for this SoC, but not a programming manual. The SoC appears to be commonly used with the _AXP199_ PMIC, which isn't supported in mainline linux, but a [datasheet](http://dl.linux-sunxi.org/AXP/AXP199%20Datasheet%20v1.01_cn.pdf) is available.
