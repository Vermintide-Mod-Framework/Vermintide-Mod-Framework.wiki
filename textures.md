# Custom GUI textures

VMF provides support for injecting custom textures into Vermintide's UI system.


<!--========================================================================-->
## Importing textures
To include a texture in your mod package, you must include at least three files:

+ A material (set) definition. Defines the shader and various maps it uses.
+ A texture definition. Defines the format of the compiled texture.
+ The texture you want to import. Must be in a valid format like PNG, DDS or TGA.

Additionally, you must instruct the compiler to include them by adding the materials into a resource package.

#### Material
```sjson
// FILE: ./materials/my_mod/my_texture.material
my_texture = {
    material_contexts = {
        surface_material = ""
    }

    shader = "gui:DIFFUSE_MAP"

    textures = {
        diffuse_map = "textures/my_mod/my_texture"
    }
}
```

#### Texture
```sjson
// FILE: ./textures/my_mod/my_texture.texture
common = {
    input = {
        filename = "textures/my_mod/my_texture"
    }
    output = {
        format = "DXT5"
        apply_processing = true
        enable_cut_alpha_threshold = true
        cut_alpha_threshold = 0.5
        mipmap_filter = "kaiser"
        mipmap_filter_wrap_mode = "mirror"
        mipmap_keep_original = false
        mipmap_num_largest_steps_to_discard = 0
        mipmap_num_smallest_steps_to_discard = 0
        srgb = true
        streamable = true
    }
}
```

#### Resource package
```sjson
// FILE: ./resource_packages/my_mod/my_mod.package

// ...
material = [
    "materials/my_mod/*"
]
// ...
```


<!--========================================================================-->
## Texture atlases
When adding multiple textures, you have two options on how to store them.
Textures can be stored standalone, or packed together inside a single bigger image (called the atlas). Packing multiple textures together can be more efficient than loading/unloading smaller textures. To be able to draw a texture inside an atlas, the game needs to know its internal coordinates. This information is stored inside an atlas settings table, which looks like this:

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

The keys are a globally unique (among ALL textures) identifier of the sub-texture, and the values are tables which have the following schema:

+ `size` _[table]_ Size of the texture, in pixels.
+ `uv00` _[table]_ Top-left UV coordinate within the atlas image, as percentages of the total width and height respectively.
+ `uv11` _[table]_ Bottom-right UV coordinate within the atlas image, as percentages of the total width and height respectively.


<!--========================================================================-->
## Properties

<!--========================================================================-->
### `atlases`
+ Type: _[table]_ A list of atlas material definitions.
  + `atlas_settings` _[table]_ An atlas material definition. Keys are numbers.
    + `[1]` _[string]_ (material_settings_file) Path to a Lua file that `return`s an atlas definition (without the file extension).
    + `[2]` _[string?]_ (material_name) Name of the regular material.
    + `[3]` _[string?]_ (masked_material_name) Name of the masked material.
    + `[4]` _[string?]_ (point_sample_material_name) Name of the point-sample material.
    + `[5]` _[string?]_ (masked_point_sample_material_name) Name of the masked point-sample material.
    + `[6]` _[string?]_ (saturated_material_name) Name of the saturated material.

A list of atlas material settings definitions. Atlas textures must be registered here so the game knows how to draw textures contained in it. All material names are optional. To only specify a later material without defining the previous ones, you must pad the table with `nil`s.

> **The `material_settings_file` must return a settings table**. This is in contrast with Vermintide's atlases, which are defined as globals.


<!--========================================================================-->
### `textures`
+ Type: _[table]_ A list of non-atlas textures.
  + `texture_name` _[string]_ Path to a material file, excluding the file extension.

A list of non-atlas textures. The textures must be the only texture contained in a material.

Normally you want to include a texture inside `atlases` or here, but not in both.


<!--========================================================================-->
### `ui_renderer_injections`
+ Type: _[table]_ A list of texture injections.
  + `injection_settings` _[table]_ Texture injection settings. Keys are numbers.
    + `[1]` _[string]_ (ui_renderer_creator) A file in which a `UIRenderer` is created.
    + `[...]` _[string]_ (new_injected_material) Material names to be injected.

A list of texture injections to be performed by VMF. To be able to use a custom texture in a Gui, the material in which it resides must be included when the Gui is created. VMF provides the renderer injection as a facility to add materials to Guis created inside `UIRenderer` in the game's code. To identify a UI renderer, the `ui_renderer_creator` property specifies the basename (without the extension) of the file creating the renderer. For example, to inject into the renderer IngameUI that's defined in the `"scripts/ui/views/ingame_ui.lua"` file, you'd specify `"ingame_ui"`.

You can find out when UI renderers are created from where by enabling the `Log UI Renderers Creation Info` option in VMF's settings. Here's an example output taken from the log when this option is enabled:

```log
UI_RENDERER CREATED BY:
  chat_manager
UI_RENDERER MATERIALS:
  [1]: material:
  [2]: materials/ui/ui_1080p_chat:
  [3]: material:
  [4]: materials/fonts/gw_fonts:
  [5]: material:
  [6]: materials/twitch_chat/twitch_emotes:
  [7]: material:
  [8]: materials/twitch_chat/extra_emotes:
```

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
                "emoji_set",
            },
            -- Atlas with regular + point sample material.
            {
                "scripts/mods/my_mod/atlas_settings/custom_career_icons_atlas",
                "custom_career_icons",
                nil,
                "custom_career_icons_point_sample",
            },
        },

        -- Standalone textures (NOT in an atlas)
        textures = {
            "custom_background",
        },

        -- Injections
        ui_renderer_injections = {
            {
                "ingame_ui",
                "materials/mods/my_mod/custom_career_icons_atlas",
                "materials/mods/my_mod/custom_background",
            },
            {
                "chat_manager",
                "materials/mods/my_mod/emoji_set_atlas",
            },
        },
    },
}
```