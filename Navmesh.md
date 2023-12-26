# Navmesh

## Preparing Workspace
- Copy the `gwnav_pluginw64_dev.dll` from your `steamapps\common\Vermintide 2 SDK\bin\plugins` folder into your `steamapps\common\Warhammer Vermintide 2\binaries\plugins` or `steamapps\common\Warhammer Vermintide 2\binaries_dx12\plugins`, depending on which version of the game you launch. 
- Save a copy of your `gwnav_pluginw64_release.dll` somewhere and rename  `gwnav_pluginw64_dev.dll` to  `gwnav_pluginw64_release.dll` (if you don't save a copy you will have to reverify files before launching into official realm).
- (Optional) subscribe to [Execute Lua](https://steamcommunity.com/sharedfiles/filedetails/?id=1705479264&searchtext=execute) mod

### Generating NavMesh

#### Background
Without access to the Stingray engine, the current way to generate navmesh in Vermintide 2, requires you manually deifine the vertices of each nav triagnle with a `Vector3` object, "push" that triagnle to nav world and then generate your `.NavData` file. We are able to generate this `.NavData` due to the GwNavGeneration methods exposed by the `gwnav_pluginw64_dev.dll` from the SDK.

#### Generation
You will need to know the number of and 3-D vertex points that constittute your triangles, how you figure this out will not be covered here. Building off the cube physics unit defined in the [[Adding Units|Adding Units#add-a-physics-object]] guide, we can easily define our navmesh as two triangle with the vertices `Vector3(12, 16, 5), Vector3(-12, 16, 5), Vector3(12, -16, 5)` and `Vector3(-12, -16, 5), Vector3(-12, 16, 5), Vector3(12, -16, 5)`, respectively. To generate the corresponding navmesh, simple load into any level and run the following lua code, either through Execute Lua or from a a function built in your mod:
```lua
local world = Managers.world:world("level_world")
local nav_world = GwNavGeneration.create(world)
GwNavGeneration.begin_push_triangle(nav_world)

GwNavGeneration.push_triangle(
    nav_world,
    Vector3(12, 16, 5),
    Vector3(-12, 16, 5),
    Vector3(12, -16, 5)
)

GwNavGeneration.push_triangle(
    nav_world,
    Vector3(-12, -16, 5),
    Vector3(-12, 16, 5),
    Vector3(12, -16, 5)
)

local absolute_output_base_dir = "C:\\SteamLibrary/steamapps/common/Warhammer Vermintide 2/binaries_dx12"
local relative_output_dir = "my_level"
local sector_name = "world"
local database_index = 1
local ok = GwNavGeneration.generate(nav_world,
    absolute_output_base_dir,
    relative_output_dir,
    sector_name,
    database_index,
    0.38, -- entity_radius
    1.6, -- entity_height
    60, -- slope_max
    0.5, -- step_max
    0.5, -- min_navigable_surface
    0.5, -- altitude_tolerance
    0.1, -- raster_precision
    3, -- cell_size
    1, -- height_field_sampling
    true -- consume_terrain
)
print("Generate result", ok)
if ok then
    local absolute_path = absolute_output_base_dir.."/"..relative_output_dir.."/"..sector_name..".navdata"
    GwNavGeneration.add_navdata_to_world(GLOBAL_AI_NAVWORLD, absolute_path, database_index)
end
```
This code will generate a `.Navdata` file at `C:\\SteamLibrary/steamapps/common/Warhammer Vermintide 2/binaries_dx12/my_level/world.NavData`. You should change the `absolute_output_base_dir` variable to match you Vermintide 2 install directory and and direct X version. Now just copy over the `world.NavData` into your mod's level directory, `levels/<my_level_name>/`, or wherever your corresponding `.level` file exists. The corresponding level now has a navmesh.
