The messages.yml file is located in **/plugins/IllegalStack/messages.yml** and can be used to change almost all messages sent by the plugin to your chosen layout/language/format, the messages file does support color codes however if you edit any values it is suggested to wrap the value in single quotes ' '  like the very first option listed in the file.

 [Translation to Espanol](https://github.com/dniym/IllegalStack/wiki/MessagesSP.yml)
```
Several placeholders are used to send data to the messages, you'll want to keep these in the messages regardless of your changes in most cases.

~author~ --> A books author (only applies to book protections)
~name~ --> A player or entity's name that triggered the message.
~contents~ --> Contents of an item frame.
~removedblocks~ --> A list of blocks removed by a protection.
~item~ --> The item type affected by a protection.
~vehicle~ --> The type/name of a vehicle an entity has mounted.
~amount~ --> The amount of a ~item~
~block~ -> the block type of a block.
@ --> The location where a exploit happened.

~value~ --> Value of a option (staff commands only)
~protection~ --> The Protection affected (staff commands/in game editor only)
~status~ --> The status of a protection, ie ON / OFF for the in game editor.
```
```
PluginPrefix: '[IllegalStack] -'
PluginTeleportText: 'Click to teleport here'
MinecartMount Prevented a ~entity~ from being able to mount a ~vehicle~ @
PlayerDisabledRidingChestedMsg &cSorry, taming creatures that can carry chests is disabled!
ChestRemoved: removed a chest from a ~entity~ @
ChestPrevented: prevented ~player~ from putting a chest on a ~entity~ @
BookRemoved: 'found a book with characters that do NOT match the specified character
  set and removed it.. Author was: ~author~'
SignRemoved: Found a sign not matching the allowed character set in the world @
SignRemovedOnPlace: detected a sign placed by ~name~ that contained characters not
  in the allowed character set.  Possible dupe machine exploit! @
SignKickPlayerMsg: Placing signs with unicode characters is NOT permitted.
ShulkerClick: 'Removed a shulker box from inside another shulker box clicked by: ~name~'
ItemFrameRemoveOnExtend: removed an item frame containing - ~contents~ on the back
  of a retracting piston @
ItemFrameRemoveOnRetract: removed an item frame containing - ~contents~ pulled by
  a sticky piston
PistonRetractionDupe: Stopped Retraction Dupe Glitch & Removed Piston @ ~removedblocks~
NetherPortalBlock: 'Blocked an entity from entering or leaving the nether: ~name~
  @'
EndPortalBlock: 'Blocked an entity from entering or leaving the end: ~name~ @'
MinecartGlitch1: 'Located and removed a minecart glitched inside another block : ~blocktype~
  @'
MinecartGlitch2: Stopped a minecart from being glitched into a block @
ZeroTickGlitch: Stopped 1.13 - 1.14 Zero tick crop growth glitch and removed (~removedblocks~)
  @
NamedItemRemovalHopper: Found an item named ~item~ in a hopper, it has been removed
  @
NamedItemRemovalPlayer: 'Found an item named: ~item~ in ~name~''s inventory, it has
  been removed. @'
ItemTypeRemovedPlayer: 'Found a blacklisted item type: ~item~ in ~name~''s inventory,
  it has been removed'
ItemTypeRemovedPlayerOnPlace '~name~ attempted to place a blacklisted item type: ~item~, it has been removed'
ItemTypeRemovedPlayerOnDrop '~name~ attempted to drop a blacklisted item type: ~item~, it has been removed'
SilkTouchBookBlocked: Stopped  ~name~ from breaking ~block~ using a silk touch book
  @
PistonHeadRemoval: A piston head was exploded.. removing an orphan piston base @
IllegalStackLogin: 'Illegal stack of items removed: ~item~ (~amount~) from player:
  ~name~ at login.'
IllegalStackOffhand: Removed an illegal stack of items from the off hand of ~name~,
  ~item~ ( ~amount~)
IllegalStackPlayerBody: 'Illegal stack of items removed: ~item~ (~amount~) from ~name~''s
  body during item scan.'
IllegalStackItemScan: 'Illegal stack of items removed: ~item~ (~amount~) from player:
  ~name~ at item scan.'
IllegalStackOnClick: 'Illegal stack of items removed: ~item~ (~amount~) from player:
  ~name~ on click in inventory.'
IllegalStackShorten: 'Fixed an illegal stack of: ~item~ (~amount~) triggered by player:
  ~name~.'
InvalidPotionRemoved: Removed invalid potion from ~name~ had the following effects: ~effects~
UnbreakableItemCleared: Removed Unbreakable flag from ~item~ found on player ~name~
CustomAttribsRemoved: Removed Custom Attributes on ~item~ held by ~name~ (~attributes~)
GlideActivateMaxBuild: Prevented ~name~ from activating an elytra while above the max build height. @
GlideAboveMaxBuild: Player ~name~ was using an elytra above the max build height, disabling glide. @
CorrectedPlayerLocation: (possible pearl glitch into block) Corrected an enderpearl teleport location for ~player~ @
StoppedPushableArmorStand: Prevented an armor stand from being lifted straight up via a piston @
StoppedPushableEntity: Prevented an entity (armor stand/end crystal/minecart) from being pushed into another entity @

PlayerDisabledBookMsg: Â§cSorry but player book editing is disabled on this server!
PlayerKickMsgFishing: Â§cAuto Clicker Fishing is not allowed on this server!
PlayerKickMsgFishMod: Â§cAttention! it looks like you may be using an Auto Fishing
  Mod...  Please change the spot you're fishing to avoid getting kicked!
PlayerSwimExploitMsg: Â§cThat villager is too busy swimming to trade with you right
  now!
PlayerCMIShulkerNest: Â§cSorry you can not put a shulker into another shulker!
PlayerDisabledHorseChestMsg: Â§cSorry, chests on horses, llamas, mules etc are disabled!
PlayerNearbyNotification: a nearby exploit was detected ~prot~
PlayerNetherBlock: Â§cSorry ~name~ players are not allowed on top of the nether!
PlayerEnchantBlocked: Â§cSorry ~name~ Enchanting this item is not permitted.
PlayerRepairBlocked: Â§cSorry ~name~ Repairing this item is not permitted.

StaffMsgSpawnerReset: A ~type~ spawner was reset to a pig spawner when broken by ~name~
  @
StaffMsgCreativeBlock: ~name~ was prevented from loading in an illegal item via the
  creative saved toolbar.
StaffMsgNetherBlock: ~name~ was prevented from accessing the top of the nether @
StaffMsgNetherFix: ~name~ has been teleported down from above the nether ceiling @
StaffMsgBookRemoved: 'Removed a writable book from player: ~name~ because player book
  creation is disabled!'
StaffProtectionToggleMsg: 'Protection: ~protection~ has been turned ~status~ by ~name~'
StaffInvalidProtectionMsg: 'Â§cYou must supply a valid protection name to add values
  to:'
StaffOptionUpdated: Â§aOption successfully updated!
StaffSingleWordsOnly: Â§cThat protection does not support multiple word arguments!
StaffStringUpdated: 'Â§aValue updated with string value: ~value~'
StaffEnchantBypass: Â§cPlease left click with the item in hand you wish to add to the
  EnchantedItemWhitelist, left click with nothing in hand or use /istack cancel to
  cancel.
StaffEnchantBypassCancel: Â§cEnchantedItemWhitelist add item mode DISABLED.
StaffEnchantBypassAdded: Â§aAdded ~itemdata~ to the EnchantedItemWhitelist!
StaffSpamFishingNotice: Â§a~player~ is spam fishing! ~casts~ casts without a 2 second
  break! @
IllegalEnchantLevel: 'Â§aFixed Enchantment Level ~enchant~.(~lvl~) on ~item~ found
  on player: ~player~'
IllegalEnchantType: 'Â§aCould not fix Enchantment ~enchant~.(~lvl~) on ~item~ found
  on player: ~player~ this enchantment is not valid for this item type!'
HeadInsideSolidBlock: Stopped ~player~ 's head from being inside a solid block while in a ~vehicle~ @
ItemTypeRemoved: Found a blacklisted item type: ~item~ in ~player~'s inventory, it has been removed
CustomAttribsRemoved2: Removed ~item~ with Custom Attributes worn by ~name~ (~attributes~)
GenericItemRemoval: ~item~ removed by protection ~protection~, found on source ~source~
StaffMsgUnderNether: ~name~ has been killed for flying under the nether floor @
StaffMsgBedExplosion: Prevented a bed from being used as an explosive @
StaffMsgDispenerFlint: 'Detected a downward facing dispenser from dispensing flint and steel which would crash the server @'
StaffMsgDropperExploit: 'Detected a hopper/dropper loop exploit and removed a dispenser/dropper @'
```