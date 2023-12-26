# Enabling the ConflictDirector
Once [navmesh](Navmesh.md) has been generated for a level, it is ready to have enemy AI, a.k.a. the Conflict Director, enabled. 

## LevelSettings Table
- Inside the level's, `LevelSettings` table definition make sure the dircector is changed from `level_editor` to one like `skaven` or `chaos`
```lua
conflict_settings = "skaven",
```

## Spawn Zones
Inside the `world_spawn_zones.lua` file, the `path_markers`, `main_paths`, `zones` and `position_lookup` will need to be defined.

### path_markers and main_paths
`path_markers` and `main_paths` together define the "main path" of a level and are used for determining the progress of the player party thorugh the map. Each of `pos` table under the `path_markers` table correspsonds to a repsective `node` table under the `main_paths` table. If a main path or path marker is outside the bounds of the level's navmesh, an error and crash will be thrown during the level load, saying as much.
```lua
local path_markers = {
	{
		kind = "good",
		main_path_index = 1,
		crossroads = "",
		marker_type = "normal",
		order = 1,
		pos = {
			0,
			0,
			2.5
		}
	},
	{
		kind = "good",
		main_path_index = 1,
		crossroads = "",
		marker_type = "break",
		order = 2,
		pos = {
			1, 1, 2.5
		}
	},
}

local main_paths = {
	path_length = 1.41421356237309,
	travel_dist = {
		0,
		1.41421356237309,
	},
	nodes = {
		{ 0, 0, 2.5},
		{ 1, 1, 2.5},
	}
}
```

### zones
#TODO
Not entirely sure what these are for. I do know they can affect what type of ambients spawn and where they spawn. The `sub` table specifies which triangles are part of the that sub zone, I think (1 corresponds to the firts triangle, 2 to the second, and so on)
just copy this table
```lua
local zones = {
	{
		roaming_set = "skaven",
		unique_zone_id = 1,
		travel_dist = 1.41421356237309,
		sub_zone_length = 1,
		sub = {
			{
				1,2
			},
			{
				2,1
			}
		},
		sub_areas = {
			[1.0] = 1,
			[2.0] = 1
		}
	},
}
```

### position_lookup
The `position_lookup` table is used for some AI logic, particularly the Gutter Runner's skulk aciton. 
```lua
local position_lookup = {
	{4, 8, 5},
	{-4, -8, 5}
}
```

### Return
To make these changes avaible to the rest of the game the `return` must updated to included the new main zones and the new main path length.
```lua
local total_main_path_length = 1.41421356237309

return {
	version = "1",
	number_of_spawns = 0,
	path_markers = path_markers,
	zones = zones,
	cover_points = {},
	num_main_zones = 1,
	position_lookup = position_lookup,
	main_paths = main_paths,
	crossroads = {},
	total_main_path_length = total_main_path_length,
}
```

After building your mod and loading into your level, you could be greeted by some newly spawned ambient enemies. Enemy AI and the Conflict Director is now enabled on your level. 

**Note:** Under some circumstances a horde may spawn in your level, but keep in mind this is due to a fallback horde spawning method when valid, hand placed, horde spawners are not avaible.

![custom_level_02](https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Framework/assets/87997987/d57e9f9b-9df5-43a3-961d-f3453b3b2f00)

