# Custom GUI textures

VMF provides support for injecting custom textures into Vermintide's UI.


<!--========================================================================-->
## Atlas and none-atlas textures
Textures can be stored standalone, or packed together inside a single bigger image (the atlas). Packing multiple textures together can be more efficient than loading/unloading smaller textures. To be able to draw a texture inside an atlas, the game needs to know its internal coordinates. This information is stored inside an atlas settings table.

**EXAMPLE**: Here's an extract of the `gui_icons_atlas`, used throught the interface:

```lua
-- FILE: scripts/ui/atlas_settings/gui_icons_atlas.lua
return {
    --[[ ... ]]
    emo_01 = { size = { 32, 32, }, uv00 = { 0.540283, 0.852539, }, uv11 = { 0.548096, 0.868164, }, },
    emo_02 = { size = { 32, 32, }, uv00 = { 0.540283, 0.940430, }, uv11 = { 0.548096, 0.956055, }, },
    emo_03 = { size = { 32, 32, }, uv00 = { 0.540283, 0.958008, }, uv11 = { 0.548096, 0.973633, }, },
    --[[ ... ]]
}
```

Where the fields are:

+ `size` _[table]_ Size of the sub-texture, in pixels.
+ `uv00` _[table]_ Top-left corner, as a percentages of the total width and height respectively.
+ `uv11` _[table]_ Bottom-right corner, as percentages of the total width and height respectively.


<!--========================================================================-->
## Properties
These properties are declared in the `custom_gui_textures` table inside [Mod data](mod-data.md).


<!--========================================================================-->
### `atlases`
+ Type: _[table?]_ A list of atlas settings.
  + `atlas_settings` _[table]_ A list of atlas properties. Keys are numbers.
    + `[1] = material_settings_file` _[string]_ Path to a Lua file that `return`s an atlas definition.
    + `[2] = material_name` _[string?]_ Name of the (regular) material.
    + `[3] = masked_material_name` _[string?]_ Name of the masked material.
    + `[4] = point_sample_material_name` _[string?]_ Name of the point-sample material.
    + `[5] = masked_point_sample_material_name` _[string?]_ Name of the masked point-sample material.
    + `[6] = saturated_material_name` _[string?]_ Name of the saturated material.

The `atlases` table defines all textures

All the material names are optional. To only specify a later material without defining the previous ones, you must pad with `nil`s.

> **The material_settings_file must return a settings table.** This is in contrast with Vermintide's atlases, which are defined as globals.


<!--========================================================================-->
### `textures`
+ Type: _[table?]_ A list of non-atlas textures.
  + `texture_name` _[string]_ Name of a material.

A list of non-atlas textures. The textures must be the only texture contained in a material.


<!--========================================================================-->
### `ui_renderer_injections`
+ Type: _[table?]_ A list of texture injections.
  + `injection_settings` _[table]_ Texture injection settings. Keys are numbers.
    + `[1] = ui_renderer_creator` _[string]_  A file in which a `UIRenderer` is created.
    + `[...] = new_injected_material` _[string]_ Material names to be injected.

A table defining texture injections that will be performed by VMF.

> **VMF has options of `Log UI Renderers Creation Info`
> ```log
> [MOD][VMF][INFO] UI_RENDERER CREATED BY:
> [MOD][VMF][INFO]    chat_manager
> [MOD][VMF][INFO] UI_RENDERER MATERIALS:
> [MOD][VMF][INFO]    [1]: material:
> [MOD][VMF][INFO]    [2]: materials/ui/ui_1080p_chat:
> [MOD][VMF][INFO]    [3]: material:
> [MOD][VMF][INFO]    [4]: materials/fonts/gw_fonts:
> [MOD][VMF][INFO]    [5]: material:
> [MOD][VMF][INFO]    [6]: materials/twitch_chat/twitch_emotes:
> [MOD][VMF][INFO]    [7]: material:
> [MOD][VMF][INFO]    [8]: materials/twitch_chat/extra_emotes:
> ```

<!--========================================================================-->
## Example

```lua
-- FILE: ./scripts/mods/my_mod/my_mod_data.lua
return {
    --[[ other mod data ]]
    custom_gui_textures = {
        atlases = {
            -- Typical atlas material.
            {
                "scripts/mods/my_mod/atlas_settings/emoji_set_atlas",
                "materials/mods/my_mod/emoji_set",
            },
            -- Atlas with regular + point sample material.
            {
                "scripts/mods/my_mod/atlas_settings/custom_career_icons_atlas",
                "materials/mods/my_mod/custom_career_icons",
                nil,
                "materials/mods/my_mod/custom_career_icons_masked",
            },
        },

        -- Textures which are *not* in an atlas.
        textures = {
            "custom_background",
        },

        --
        ui_renderer_injections = {
            {
                "ingame_ui",
                "materials/mods/my_mod/custom_background",
                "materials/mods/my_mod/custom_career_icons",
                "materials/mods/my_mod/custom_career_icons_masked",
            },
            {
                "chat_manager",
                "materials/mods/my_mod/emoji_set_01",
                "materials/mods/my_mod/emoji_set_02",
            },
        },
    },
}
```
