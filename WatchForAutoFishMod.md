## ON BY DEFAULT - Affects ALL Versions 
Detects automatic fishing mods that cast and reel in fish that mimic regular player fishing, this is not an instantaneous detection and does not detect auto fishing on the first attempt..  Actual players may be detected as auto fishing, however they are sent a warning message to let them know they need to find a new spot to fish.

***
To enable / disable this protection use the following command: **/istack toggle WatchForAutoFishMod**

***
* <A href="https://github.com/dniym/IllegalStack/wiki/MaxFishAllowedBeforeKick">MaxFishAllowedBeforeKick</a> - This is the number of fish a player is allowed to catch before they are kicked (once detected for auto fishing).
* <a href="https://github.com/dniym/IllegalStack/wiki/WarnPlayerThenKickInsteadOfNotify">WarnPlayerThenKickInsteadOfNotify</a> - This setting defaults to false, and staff is notified when a player is suspected of using an auto fishing mod.  If set to true the player will be warned right before they're about to be kicked after the plugin has detected they are using an auto-fishing mod.
* <a href="https://github.com/dniym/IllegalStack/wiki/MaxFishToNotifyStaffThenBlock">MaxFishToNotifyStaffThenBlock</a> - If Notify instead of kick is set to true, then staff will be notified once the plugin has detected a player using an auto fish mod after they catch this many fish.