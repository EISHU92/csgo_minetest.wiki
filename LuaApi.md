# API
## Global variables
* `time`: Timer (In seconds)
* `has_bomb`: Name of bomb holder or ""/nil
* `c4 table`: Contains: {planted=false (If planted), pos = {x, y, z} (Position of bomb or 1), planter = "Richard" (Name of planter or nil)}
* `csgo table`: Core table, **Too much to be put here**
* `kills table`: Contains all players with stats: {kills = 0 (Amount of players killed or 0), deaths = 0 (Amount of deaths or 0), team = "counter" (Team 'for summary')}
## Callbacks
All Callbacks has 2 tables: call and csgoc
* `call.register_on_new_match()`: Called when a match starts
* `call.register_on_end_time()`: Called when time reaches 0 (Like timed out)
* `call.register_on_player_join_team()`: Called when a player joins team (Counter, Terrorist, Spectator)
* `call.register_on_kill_player(function(victim, killer, killer_team, victim_team) end)`: Called when a player die (Only if player are in team)
* `call.register_on_timer_commence()`: Called when shop time / prepare time reach 0
* `call.register_on_new_matches()`: Called when all matches (Default 15) reach 0
* `call.register_on_end_match(function(winner_team) end)`: When a team win or timer reach 0
## Essentials
**About csgo global table**
* `csgo.pot[name]` return a team of the player or nil (also `csgo.check_team(player)` does it too!)
* `csgo.team[team].count` returns a count of players in mentioned team
* `csgo.team[team].players` returns a table with players name, `{gustavo=true}`
* `csgo.pot2[name]` returns the real team of a player, not modified from `csgo.spectator()`
## Api from csgo core
* `csgo.enemy_team(team)` returns a enemy team of mentioned team else returns false & 'nothing'
* `csgo.get_team_colour(team)` return color string or "#FFFFFF"
* `csgo.random_player(team)` returns a random player from mentioned team
* `csgo.check_team(player)` returns team name or "spectator"
* `csgo.send_message(msg, team, player)`: Send message to a team, if player, need to be with a space, like "Richard".." "
* `csgo.blank(player, team)`: Makes player had no team, with last specified team or nothing
* `csgo[counter or terrorist or spectator](player, force)`: Makes player be in each specified team.
## Api from cs_tools
* `Declare(name of var, contents)`: Declares a global variable without getting warnings, with _G[name of var] = contents
* `Player(player)`: Return userdata or nil, for secure
* `Name(player)`: Return username or nil ^^
* `DESTROY_THE_ENTIRE_UNIVERSE()`: easter egg, do not use this, its: _G = {}
* `core.get_connected_names()`: Returns all connected players but with string, like {"gustavo", "Richard"}
* `AddPrivs(player, table_with_privs)`: Add privs to player without deleting other privs, also works to delete privs
* `Randomise("", table)`: Return a random selected thing from mentioned table
* `RandomPos(pos, rad)`: Return a random pos from radius
* `FindItem or ItemFind(player, item)`: Returns true if item have been found in player inventory
* `Inv(player)`: Returns InvRef from player (with secure of Player(player))
## Api from annouce core
* `annouce.publish_to_players(msg, color)`: Publish a message to all players like Terrorists wins the round!, color must be a number and a valid color
* `annouce.winner(team, skill)`: Publish winner (team), and skill.
## C4 API
* `c4.get_planter()`: Returns name of planter or "no one"
* `c4.plant_bomb_at(position, name)`: Position=position and name is player name
* `c4.remove_bomb()`: Removes the bomb block that was planted, if bomb is not planted this wont crash
* `c4.remove_bomb2()`: Removes bomb block and clears the position & player & if it was planted = false
* `c4.get_status()`: Returns boolean if the bomb is planted or not
* `c4.bomb_now()`: Blow the bomb, but this won't touch the cs_match to finish match. defuser and cs_timer do it
## Cs_Match API
* `cs_match.finish_match(team)`: Finishes match with team, else it crash if no team (from assert())
* `cs_match.finished_match(team)`: **DEPRECATED** Finishes match with team, else it will crash if not team (from: attempt to index a nil value) or big bug
* `cs_match.start_matches()`: Core1 uses it, using more 1 time may crash or bug
## Cs_Timer API
* `ctimer.on_end_type(type)`: Modes: c4 (Currently one), sets other option for not random team select when it times out
* `ctimer.disp_time(number)`: Returns Seconds converted to minutes
* `ctimer.reset()`: Resets timer, with default time (seconds) and default color
* `ctimer.pause()`: Resets timer and put 20 seconds and send a global message `Buy armor & rifles or pistols for the fight!`
* `ctimer`: Global Table
## Armor API
* `armor.get_value(player)`: Returns `fleshy` value, 20-120, if player not specified returns 0
* `armor.set_value(player, value)`: Sets armor value to player, if value is -1 is immortal, values must be 20 to 120, upgrades hud too
* `armor.set_to_nil(player)`: **Test function** makes player immortal by using `armor.set_value(player, -1)` **May crash of not being supported**
* `armor.upgrade_hud_armor(player)`: Upgrades the player hudbar armor