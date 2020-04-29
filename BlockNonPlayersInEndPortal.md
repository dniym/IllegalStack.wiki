## ON BY DEFAULT - Affects ALL Versions w/ End Portals
This setting prevents non player entities from traveling through the end portal (typically horses and donkeys but includes any entity that has an inventory). This exploit is used to duplicate the contents of a entities inventory by killing them just as they enter the portal, this setting also defeats sand / falling block dupers.
-
As of version 2.1.2a upon killing the ender dragon, any non-player entities found in the fountain location will be launched out to prevent them from being lost when the portal respawns.   This protection lasts for approximately 30 seconds to allow the dragon to die and the standard portal protection to kick in.

* Youtube demonstration video: https://youtu.be/H9UWGfg-Y1E

***
To enable / disable this protection use the following command: **/istack toggle BlockNonPlayersInEndPortal**

***
* <A href="https://github.com/dniym/IllegalStack/wiki/EndWhiteList">EndWhiteList</a> - Add any entities you would like to be able to travel to the end.   Be warned if the creature is able to pick up items or have an inventory players WILL be able to dupe on your server.
* <a href="https://github.com/dniym/IllegalStack/wiki/EndWhiteListMode">EndWhiteListMode</a> - If TRUE this list is a whitelist, if FALSE this list is a blacklist.
* <a href="https://github.com/dniym/IllegalStack/wiki/NotifyBlockedPortalAttempts">NotifyBlockedPortalAttempts</a> - Notify staff whenever a portal attempt is blocked, this option is OFF by default as sand duper setups can be very spammy.