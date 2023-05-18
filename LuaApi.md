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