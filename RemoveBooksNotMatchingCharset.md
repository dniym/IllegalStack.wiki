## ON BY DEFAULT - Affects ALL Versions w/ End Portals
Automatically delete any written book that does not match the charset specified in the configuration (and if the author is NOT on the whitelist).  This exploit is used to create books full of garbage characters that will increase the size of a chunk past what the server will save.  It prevents a chunk from being properly saved and allows players to dupe.  This protection also applies to signs placed in the world.

* Youtube demonstration video: https://youtu.be/uw7vEGhKoH8

***
To enable / disable this protection use the following command: **/istack toggle RemoveBooksNotMatchingCharset**

***
* **<A href="https://github.com/dniym/IllegalStack/wiki/ValidCharset">ValidCharset</A>** - This is the currently set character set that IllegalStack compares sign and book text to, if you have book/sign protections enabled.   Any character that is NOT part of this charset is considered illegal and helps find exploited books and signs.  If you need to change this value a list of valid character sets can be found here: https://docs.oracle.com/javase/7/docs/technotes/guides/intl/encoding.doc.html
* **<A href="https://github.com/dniym/IllegalStack/wiki/BookAuthorWhitelist">BookAuthorWhitelist</a>** - Any player names added to this list will bypass all book creation restrictions.
* **<A href="https://github.com/dniym/IllegalStack/wiki/PageCountThreshold">PageCountThreshold</a>** - Number of pages containing Illegal Characters that can be found per book before it is flagged as illegal.
* **<A href="https://github.com/dniym/IllegalStack/wiki/DisableBookWriting">DisableBookWriting</a>** - Disable ALL player book writing, any book and quill that is edited (by a player not on the BookAuthorWhiteList) will be removed and a message sent to the player.  This option is off by default and was a user requested feature.


