# This game has a big amount of commands, for administration.

## Commands from **Core**
* `cs_match_start`: **May Crash of bug the round** Destroys the current round and commences new
* `cs_timer_set`: Sets the timer to specified time, (Seconds, not 5:32)
* `grantprivs`: **Obsolete** grant modes to specified player, (admin/moderator), syntax: /grantprivs <admin or moderator> <player name>
* `lteams`: Returns a list of players in each team and counted players
* `queue_restart`: After finished all matches, server restarts
* `revokeprivs`: **Obsolete** revoke modes of specified player, syntax: /revokeprivs <admin or moderator> <player name>
* `show_reports`: Show reports, else returns `Empty.`
* `report`: Report something, the user/bug and the description are saved in world storage, to see=^^
### **Test commands, Do not use!!**
* `no`: Breaks all in world
* `t`: **Unknown command, not recognized**
## Commands from bank
* `add_value`: Add a money value to yourself, **Warning: may override your current money**
* `rm_value`: Remove an amount of money of yourself, **May crash cause not fixed some bugs**
## Items hud commands
* `helper_hud`: Switch to hotbar or item list for show items.
## Cs Maps manager commands
* `set_next_map`: By-Name selects the map, when all rounds finishes this map will start for next rounds
## Summary core commands
* `s / summary`: Shows summary
## If map maker is on, map maker commands
* `gui`: Shows the map maker GUI, see _[Maps section](https://github.com/EISHU92/csgo_minetest/wiki/Maps)_