The main configuration is handled in `config.lua`.

```lua
Config = Config or {}

-- Debugging options
Config.Debugging = false             -- Set to true to enable console debugging messages
Config.DebuggingTarget = false       -- Set to true to visualize prospecting targets in-game

Config.prospecting_areas = {
    {
        name = "General Prospecting Grounds", -- Unique name for the area
        points = {                            -- Table of vector2 points defining the polygon area
            vector2(1558.1010742188, 6627.3461914062),
            -- ... more vector2 points
        },
        minZ = -2.6502338647842,              -- Minimum Z-coordinate for target generation within the area
        maxZ = 5.981060028076,                -- Maximum Z-coordinate for target generation within the area
        size = 50.0,                          -- (Not explicitly used in provided code, but present in config)
        amount = 10,                          -- Minimum number of prospecting targets to maintain in this area
        difficulty = 1.0,                     -- Multiplier for scanner distance, affecting how quickly the scanner reacts (1.0 is default)
        item_pool = {                         -- Table of items that can be found in this area
            {item = "sandwich", valuable = false, weight = 50},       -- Item name, whether it's valuable, and its weight for random selection
            {item = "water_bottle", valuable = false, weight = 30},
            {item = "empty_baggy", valuable = true, weight = 20},
        }
    },
    -- ... add more prospecting areas here
}
```