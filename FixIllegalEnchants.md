## OFF BY DEFAULT - (Affects All Versions)
Will correct any enchantment level found that is larger than vanilla minecraft allows, this option is OFF by default because there are currently no known exploits that allow for the creation of such items.   However; plugins do sometimes create ultra strong items, or if you've had an admin who used the /give command to create some really OP things then this option will remove those items.
* Fixes any enchantment that has its level greater than the vanilla limits (Unbreaking 10 on a pickaxe), and reduces it to the highest vanilla allowed level.
* Removes any enchantment found on an item that could not normally be put there (Damage_All on a stick, Infinity on a shovel)
***
To enable / disable this protection use the following command: **/istack toggle FixIllegalEnchants**

***
* **<A href="https://github.com/dniym/IllegalStack/wiki/MinecartBlockWhiteList">EnchantedItemWhiteList</a>** - Will skip fixing any item exactly matching the type,name and lore.