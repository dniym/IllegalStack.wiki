## OFF BY DEFAULT - Obscure or User Requested Feature
# NOTE
This feature is probably not needed on most servers, it was added at the request of a user and would only ever be used under very special circumstances.
***
If this setting is set to TRUE, any item matching the name will be destroyed, useful if you have items taken out of GUI's due to another plugins bug.   OFF by default (User Requested Feature)

***
To enable / disable this protection use the following command: **/istack toggle RemoveItemsMatchingName**

***
* <A href="https://github.com/dniym/IllegalStack/wiki/ItemNamesToRemove">ItemNamesToRemove</a> - Item names to watch for.
* <a href="https://github.com/dniym/IllegalStack/wiki/ItemLoresToRemove">ItemLoresToRemove</a> - Item lores to watch for.
* <a href="https://github.com/dniym/IllegalStack/wiki/NameLoreStrictMatchMode">NameLoreStrictMatchMode</a> - If this value is true, then the item name or lore line must EXACTLY match including color codes, when set to false as long as the text is included in the lore or name a match will be detected.
* <A href="https://github.com/dniym/IllegalStack/wiki/BlockEnchantingInstead">BlockEnchantingInstead</a> - If this value is true then prevent players from enchanting the matched item.
* <A href="https://github.com/dniym/IllegalStack/wiki/BlockRepairsInstead">BlockRepairsInstead</a> - If this value is true then prevent players from repairing the matched item.