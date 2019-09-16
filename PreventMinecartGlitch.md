## ON BY DEFAULT - Affects ALL Versions 
Prevents players using pistons to push a block or push a mincart into a block, this exploit is typically used in collection systems like glitching a minecart into a magma block to prevent items from being destroyed by the magma block if they land on it.


***
To enable / disable this protection use the following command: **/istack toggle PreventMinecartGlitch**

***
* **<A href="https://github.com/dniym/IllegalStack/wiki/ValidCharset">ValidCharset</A>** - This is the currently set character set that IllegalStack compares sign and book text to, if you have book/sign protections enabled.   Any character that is NOT part of this charset is considered illegal and helps find exploited books and signs.  If you need to change this value a list of valid character sets can be found here: https://docs.oracle.com/javase/7/docs/technotes/guides/intl/encoding.doc.html
* **<A href="https://github.com/dniym/IllegalStack/wiki/MinecartBlockWhiteList">MinecartBlockWhiteList</a>** - If you add a material type here, IllegalStack will allow a minecart to be glitched into that type of block.

* **<A href="https://github.com/dniym/IllegalStack/wiki/RemoveExistingGlitchedMinecarts">RemoveExistingGlitchedMinecarts</a>** - This setting will detect minecarts that have been previously glitched into a block, It is recommended to only turn this setting on if you know players have glitched minecarts in your worlds, once you're sure it's been removed turn this feature back off for performance reasons.
