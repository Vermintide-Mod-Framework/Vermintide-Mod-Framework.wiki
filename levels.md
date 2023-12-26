# Custom Levels

## Preparing Workspace
- Create a new folder in the root of the mod `levels`, with a sub-folder `<my_level_name>`.
- If you are running an older version of VMB you will want to copy the entire contents of your `/steamapps/common/Vermintide 2 SDK/core` folder into your mod's `/core` folder.
- Add the following lines to your `<mod-name>.package` file

#### <mod-name>.pacakge
```sjson
lua = [
	"scripts/mods/ExampleLevel/*"
	"levels/*"
]

level = [
	"levels/*"
]
```

- Inside your `/steamapps/common/Vermintide 2 SDK/core` folder (or inside your mod's `core/` folder), create a new folder `editor_slave/materials` and a file inside this folder, `prototype_set.material`.

#### prototype_set.material
```sjson

parent_material = "core/stingray_renderer/shader_import/standard"
textures = {
}
variables = {
	base_color = {
		type = "vector3"
		value = [
			1
			0.333333333333333
			0
		]
	}
	emissive = {
		type = "vector3"
		value = [
			0
			0
			0
		]
	}
	emissive_intensity = {
		type = "scalar"
		value = 1
	}
	metallic = {
		type = "scalar"
		value = 0
	}
	roughness = {
		type = "scalar"
		value = 0.91
	}
	use_ao_map = {
		type = "scalar"
		value = 0
	}
	use_color_map = {
		type = "scalar"
		value = 0
	}
	use_emissive_map = {
		type = "scalar"
		value = 0
	}
	use_metallic_map = {
		type = "scalar"
		value = 0
	}
	use_normal_map = {
		type = "scalar"
		value = 0
	}
	use_roughness_map = {
		type = "scalar"
		value = 0
	}
}
```

## Setting Up the Level files
In the `levels/<my_level_name>` folder, create two files `world.level` and `world_spawn_zones.lua`.

#### world.level
- Note that the unit provided in the unit block is found in the `/steamapps/common/Vermintide 2 SDK/core/units/` folder. You can put any number of units in this unit block, so long as they are included in your mod. Here we are only including one unit, to have a for the player characters to spawn in at.
```sjson
entities = [
]
flow = {
	nodes = [
	]
}
level_references = [
]
level_settings = {
	num_background_units = 1
	sound_environment = ""
	timpani_sound_environment = "default"
}
navmeshes = [
]
object_sets = {
}
particle_effects = [
]
prototypes = [
]
scatter = [
]
sounds = [
]
splines = [
]
stories = [
]
triggers = [
]
units = [
	{
		cameras = {
		}
		data = {
		}
		id = "<my-units-uuid>"
		lights = {
		}
		material = ""
		materials = {
		}
		name = "spawner"
		pos = [
			0,
			0,
			0
		]
		rot = [
			0
			0
			0
			0
		]
		scl = [
			1
			1
			1
		]
		type = "core/units/cubemap_probe"
	}
]
volumes = [
]
```

#### world_spawn_zones.lua
- This file will be used later when we wish to add enemy AI and the Conflict Director to the map. For now it's purpose is to prevent crashing, so it must still be included.
```lua
local path_markers = {}

local main_paths = {}

local zones = {}

local position_lookup = {}

local total_main_path_length = 0

return {
	version = "1",
	number_of_spawns = 0,
	path_markers = path_markers,
	zones = zones,
	cover_points = {},
	num_main_zones = 0,
	position_lookup = position_lookup,
	main_paths = main_paths,
	crossroads = {},
	total_main_path_length = total_main_path_length,
}
```

## Setting Up Hooks

Because we do not have full access to Fatshark's game engine, it is neccesary to include a number of hooks that will handle and acocunt for our particular mod workflow and assets. Inside your `scripts/mods/<mod-name>/<mod-name>.lua` file place the following hooks:

- the hooks on these PackageManager methods, tell the game's PackageManager that our mod package loading is handled by vmf and doesn't not need to be handled by this class
```lua
local mod_package_name = "resource_packages/<mod-name>/<mod-name>"

mod:hook(PackageManager, "load", function(func, self, package_name, reference_name, callback, asynchronous, prioritize)
	if package_name == mod_package_name then
		return mod:load_package(package_name)
	else
		return func(self, package_name, reference_name, callback, asynchronous, prioritize)
	end
end)

mod:hook(PackageManager, "has_loaded", function(func, self, package_name, reference_name)
	if package_name == mod_package_name then
		return mod:package_status(package_name) == "loaded"
	else
		return func(self, package_name, reference_name)
	end
end)

mod:hook(PackageManager, "unload", function(func, self, package_name, reference_name)
	if package_name == mod_package_name then
		return mod:unload_package(package_name)
	else
		return func(self, package_name, reference_name)
	end
end)
```

- the hook on `Level.get_data` is so we can use an shading enviroment already present in game, without defining our own
```lua
local level_key = "<my_level_name>"

mod:hook(Level, "get_data", function(func, level, key)
	local result = func(level, key)
    local lvl_key = Managers.level_transition_handler:get_current_level_keys()
    print('Shading enviroment '..tostring(result))
	if key == "shading_environment" and lvl_key == level_key then
		-- Use the keeps shading environment because we don't have our own yet
        return "environment/honduras_keep_02"
	end
	return result
end)
```

- the hook on `AdventureSpawning.get_spawn_point` is to tell the game where to to spawn our player characters at
```lua
mod:hook(AdventureSpawning, "get_spawn_point", function(func, self)
	local game_mode = Managers.state.game_mode
	local default_state = "default"
	local prior_state = Managers.mechanism:get_prior_state() or default_state
	local spawn_points = self._spawn_points[prior_state] or self._spawn_points[default_state]
    local lvl_key = Managers.level_transition_handler:get_current_level_keys()

	if spawn_points == nil and lvl_key == level_key then
		local world = Managers.world:world("level_world")
		local spawners = World.units_by_resource(world, "core/units/cubemap_probe")

		for _, unit in ipairs(spawners) do
			if game_mode then
				game_mode:flow_callback_add_spawn_point(unit)
			end
		end
	end

	return func(self)
end)
```

## Defining the LevelSettings and NetworkLookup tables

So we can easily trigger the loading of our level, we will be using the in game level transition systems, which require at minimum a couple tables to be setup, to handle the custom level.

#### LevelSettings table
```lua
LevelSettings["<my_level_name>"] = {
	conflict_settings = "level_editor",
	no_terror_events = true,
	package_name = "resource_packages/<mod-name>/<mod-name>",
    packages = {
        "resource_packages/levels/inn_dependencies",
		"resource_packages/levels/inn",
	},
	player_aux_bus_name = "environment_reverb_outside",
	environment_state = "exterior",
	knocked_down_setting = "knocked_down",
	ambient_sound_event = "silent_default_world_sound",
	level_name = "levels/<my_level_name>/world",
	level_image = "level_image_any",
	loading_ui_package_name = "loading_screen_1",
	display_name = "<my_level_name>",
	source_aux_bus_name = "environment_reverb_outside_source",
	level_particle_effects = {},
	level_screen_effects = {},
	locations = {},
    mechanism = "adventure",

    level_id = "<my_level_name>",
}
```

#### NetworkLookup table
```lua
level_id = mod.level_id or #NetworkLookup.level_keys + 1
NetworkLookup.level_keys[level_id] = "<my_level_name>"
NetworkLookup.level_keys["<my_level_name>"] = level_id
```

## Starting the Level

To easily start this level, we will use a chat command.
```lua
mod:command("<my_level_name>", "Load into the custom level", function()
    Managers.state.game_mode:start_specific_level("<my_level_name>")
end)
```

Now build the mod, and when in game; type `/"<my_level_name>"` into the chat. Once the level has loaded in you should see something like the below picture. You'll be in free fall and if you have bots enabled they will die after some time. When they try to respawn, your game will crash. It is recomend you disable bots until the level is in a more complete state.

![custom_level](https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Framework/assets/87997987/5c75e7fd-8298-4c3a-aa57-8d66adfd5090)

## Adding onto the Level
### [[Adding Units|Adding Units]]
### [[Navmesh|Navmesh]]
### [[Enabling the Conflict Director|Enabling the ConflictDirector]]