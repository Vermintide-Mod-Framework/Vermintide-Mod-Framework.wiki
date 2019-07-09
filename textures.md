# Custom GUI textures

VMF provides support for injecting custom textures into Vermintide's UI. Registering textures using these methods is required to be able to use them within the existing UI widgets.


<!--========================================================================-->
## Atlas textures
A texture is called an "atlas" when multiple small images, such as icons, are bundled together into a single larger image. This saves the overhead of storing and loading each image file individually and is therefore the preferred method for icons or other small textures.

In order for the game to know about the different textures stored within a single atlas image, a special Lua file containing the atlas definitions has to be created as well. Such an atlas definition looks like this:

```lua
return {
  icon_01 = {
    size = { 32, 32 },
    uv00 = { 0.540283, 0.852539 },
    uv11 = { 0.548096, 0.868164 },
  },
  icon_02 = {
    size = { 32, 32 },
    uv00 = { 0.540283, 0.940430 },
    uv11 = { 0.548096, 0.956055 },
  },
  icon_03 = {
    size = { 32, 32 },
    uv00 = { 0.540283, 0.958008 },
    uv11 = { 0.548096, 0.973633 },
  },
}
```

Each entry in the table corresponds to a single image in the atlas texture.
The key (e.g. `icon_01`) is the identifier used to choose that particular texture in an UI widget. It is important that this name is unique across all textures defined by the game or other mods.
The settings table defines the actual texture:

+ `size` _[table]_ Size of the texture, in pixels.
+ `uv00` _[table]_ Top left UV coordinate within the atlas image, as a percentage of the total width and height respectively.
+ `uv11` _[table]_ Bottom right UV coordinate within the atlas image, as percentages of the total width and height respectively.

> It is important to note that the definition file has to `return` the table, as opposed to atlases of the base game, which write their settings into global tables.

Atlas textures are registered with VMF within the [`mod_data`](mod-data.md) table like this:

```lua
-- scripts/mods/my_mod/my_mod_data.lua
local mod_data = {
  name = "My Cool Mod",
  -- ...
  custom_gui_textures = {
    atlases = {
      {
        "scripts/mods/my_mod/atlas_settings/my_atlas",
        "materials/mods/my_mod/my_texture",
      },
    },
  },
}
```

The field `custom_gui_textures` is a table that holds all settings related to custom GUI textures. Its `atlases` field expects a list of tables, each defining an atlas material:

+ Type: _[table]_ Atlas material definitions. Fields have to be specified in list (or array) syntax.
    + `[1] = material_settings_file` _[string]_ Path to a Lua file that `return`s an atlas definition (without the file extension).
    + `[2] = material_name` _[string?]_ Name of the regular material.
    + `[3] = masked_material_name` _[string?]_ Name of the masked material.
    + `[4] = point_sample_material_name` _[string?]_ Name of the point-sample material.
    + `[5] = masked_point_sample_material_name` _[string?]_ Name of the masked point-sample material.
    + `[6] = saturated_material_name` _[string?]_ Name of the saturated material.

All material names are optional. To only specify a later material without defining the previous ones, you must pad with `nil`s. In most cases you will want to use the regular material, as shown in the example above.

<!--========================================================================-->
### Regular textures
Full-sized textures, such as background images, do not need any Lua definitions. They can be registered as is in `mod_data.custom_gui_textures.textures` like this:

```lua
-- scripts/mods/my_mod/my_mod_data.lua
local mod_data = {
  name = "My Cool Mod",
  -- ...
  custom_gui_textures = {
    textures = {
      "materials/mods/my_mod/my_bg_texture",
    },
  },
}
```

In this case the table simply receives a list of strings, each pointing to a single material file:

+ Type: _[table]_ A list of non-atlas textures.
  + `texture_name` _[string]_ Path to a material file, excluding the file extension.

The material's name (as defined in the `.material` file) is used as key to reference this texture in UI widgets. As with the atlases, these names have to be unique across both the base game and all mods.

> It is not necessary to register atlas textures in this table.

<!--========================================================================-->
### Renderer injections
Even after registering a texture with VMF using one of the above methods, they are still not known to the game's UI. For this, they have to be injected into the renderer class that handles the part of the UI that your texture is to be used in (e.g. the HUD or the  chat window). In the `ui_renderer_injections` table, you define which materials to inject into a renderer:

```lua
return {
    name = "My Cool Mod",
    -- ...
    custom_gui_textures = {
        ui_renderer_injections = {
            {
                "ingame_ui",
                "materials/mods/my_mod/my_bg_texture",
                "materials/mods/my_mod/my_atlas"
            },
        },
    },
}
```

The syntax of this setting is similar to the `atlases` table: It expects a list of tables, and each table defines the renderer to inject into and an arbitrary amount of materials to inject.

+ Type: _[table]_ Texture injection settings.
  + `[1] = ui_renderer_creator` _[string]_  Base name without extension of the file in which a `UIRenderer` is created. Example: `"scripts/ui/views/ingame_ui.lua" -> "ingame_ui"`.
  + `[...] = new_injected_material` _[string]_ Materials to inject.

Injections can be debugged by turning on the `Log UI Renderers Creation Info` option within VMF's settings. This will make VMF log information like this every time a UI renderer is created:

```log
[MOD][VMF][INFO] UI_RENDERER CREATED BY:
[MOD][VMF][INFO]    chat_manager
[MOD][VMF][INFO] UI_RENDERER MATERIALS:
[MOD][VMF][INFO]    [1]: material:
[MOD][VMF][INFO]    [2]: materials/ui/ui_1080p_chat:
[MOD][VMF][INFO]    [3]: material:
[MOD][VMF][INFO]    [4]: materials/fonts/gw_fonts:
[MOD][VMF][INFO]    [5]: material:
[MOD][VMF][INFO]    [6]: materials/twitch_chat/twitch_emotes:
[MOD][VMF][INFO]    [7]: material:
[MOD][VMF][INFO]    [8]: materials/twitch_chat/extra_emotes:
```

<!--========================================================================-->
## Full Example
Here is a full example of the `mod_data.custom_gui_textures` field:

```lua
-- scripts/mods/my_mod/my_mod_data.lua
return {
    name = "My Cool Mod",
    -- ...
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

        -- Other textures
        textures = {
            "custom_background",
        },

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
