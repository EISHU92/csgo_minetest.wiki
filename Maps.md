# Maps
A map is a container of buildings and structures that allows players interact with it, hiding, camping for matches.
A map file structure is:
Map Carpet:
* `map.conf`: Map config to be recognized
* `map.mts`: Map file
* `init.lua`: If `enable_functions` boolean is true, this will initialize when server starts (Currently used for register nodes)
* `skybox_*.png`: Skybox files (Optional)
* `(Custom data)`: Used by `init.lua`