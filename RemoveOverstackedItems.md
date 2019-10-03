## ON BY DEFAULT - Affects ALL Versions 
Detects and removes items that have amounts larger than the vanilla stack size, other than an admin using /give or /more on a non-stackable item there shouldn't currently be a way for players to overstack items.   However; if you're using a 1.12 world that has been upgraded the chance is VERY high your server has some of these items, as the dupe that overstacked them was extremely simple to do.

* Youtube demonstration video: https://www.youtube.com/watch?v=9M7s3seqX0g

This would result in people duping stacks of enchanted diamond armor, swords etc, then loading them inside shulker boxes and doing it again, creating TONS of duped items, many of these get stored by players for literal YEARS.

***
To enable / disable this protection use the following command: **/istack toggle RemoveOverstackedItems**

***
* <A href="https://github.com/dniym/IllegalStack/wiki/IllegalStackMode">IllegalStackMode</a> - If TRUE the whitelist is a whitelist, if FALSE this list is a blacklist.
* <a href="https://github.com/dniym/IllegalStack/wiki/AllowStack">AllowStack</a> - Items added to this list can be larger than the vanilla stack sizes, ie Potions/Ender Pearls
* <a href="https://github.com/dniym/IllegalStack/wiki/PreventOverStackedItemInHoppers">PreventOverStackedItemInHoppers</a> - Removes overstacked items if they are found inside hoppers, this can be turned off safely if you do not have players with large stored amounts of overstacked items... If off players can use hoppers to extract items from a large stack one by one.
* <a href="https://github.com/dniym/IllegalStack/wiki/FixOverstackedItemInstead">FixOverstackedItemInstead</a> - Instead of removing the entire stack, set the stack to the maximum stack size for that item type.
* <a href="https://github.com/dniym/IllegalStack/wiki/AllowStackForGroup">AllowStackForGroup</a> - Items added to this list will be allowed for players with the IllegalStack.GroupStack permission. (You can add a * here to allow players with this permission to overstack ANY item).
* <a href="https://github.com/dniym/IllegalStack/wiki/RemoveItemTypes">RemoveItemTypes</a> - Item types (eg STRUCTURE_BLOCK) added to this list will be removed if found in a players inventory, useful if players on your server have obtained blocks you do not wish for them to have such as Bedrock.