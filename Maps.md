A map is a container of buildings and structures that allows players interact with it, hiding, camping for matches.

A map file structure is:

Map Carpet:
* `map.conf`: Map config to be recognized
* `map.mts`: Map file
* `init.lua`: If `enable_functions` boolean is true, this will initialize when server starts (Currently used for register nodes)
* `skybox_*.png`: Skybox files (Optional)
* `(Custom data)`: Used by `init.lua`

## Map Maker
Enabling `cs_map.mapmaking` in minetest config will enable map maker.

Here is a list of things that a map need
* Physics (Optional)
* Sectors (Sector A & B)
* Areas (Used for identify different areas names from map, Eg: In the hidden tunnels near Sector B)
* Good config, a map may cause a crash of bad configuration, like rotation & high_level & others
* Don't had a malicious code in `init.lua` (It will be always checked before a upload.)
* License (For no legal problems)
* Author (if no name then singleplayer)
## Map Maker GUI
![GUI](https://github.com/EISHU92/csgo_minetest/blob/40e1c64991acf86c4eba3d8c9bb7cc50085305a7/screenshots/gui.png) 

Very very colored but med complex

### Steps to make a map
1. Set your position for a map, by setting manually the coords or by using player position button
2. Emerge the area (for no errors or crash in loading map (always not))
3. Place Barriers, maybe it will take seconds or minutes depending on the mass of the map
4. Build or nothing in your map
5. Set positions for each team (Counter and terrorist, not spectator) by placing counter and terrorist nodes in each part of the map
6. Only if wanted for put name to every area: Search `area` in inventory, get the block, and put in the areas to name it
7. Set Bomb areas (Sector A & B), must don't be so close from terrorist and counters.
8. Set Physics (Optional)
9. Set **Title** of the map Eg: The moon, T. Name of the map Eg: the_moon, And Author (or singleplayer)
10. Export

### Tips to remember!
R = Radius, Example:

![Demo](https://github.com/EISHU92/csgo_minetest/blob/ad1c20f661dbae5636c170f5dd811663971ab3ba/screenshots/demo.png)

Image: 500x500 (Blocks/Pixels)

Center: 255, 255 (Blocks/Pixels)

Red Line: Radius (255 blocks/pixels)

Every line that extent was from center to the sides has resemblings 255-250 pixels (Not in corners)







