# Custom Mouse Cursors

## Importing mouse cursors

In order to use a custom cursor in your mod you will need three files:

1. The image you want to use, in a supported format (DDS, png, etc...)
2. A texture definition file
3. A mouse cursor definition file

You then need to tell the compiler to include these files by adding the mouse cursor definition to a resource package.

#### Texture definition

```sjson
// FILE: ./textures/my_mod/my_texture.texture
common = {
    input = {
        filename = "textures/my_mod/my_image" // Path to the image without the file extension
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

#### Mouse Cursor definition

```sjson
// FILE: ./cursors/my_mod/my_cursor.mouse_cursor
texture = "textures/my_mod/my_texture" // Path to the .texture file without the file extension
```

#### Resource package

```sjson
// FILE: ./resource_packages/my_mod/my_mod.package

// ...
mouse_cursor = [
    "cursors/my_mod/*"
]
// ...

```

## Using mouse cursors

Once your cursor and texture are successfully compiling you can enable it through lua.

```lua
Window.set_cursor("cursors/my_mod/my_cursor") -- Path to the .mouse_cursor file without the file extension

-- In order to reset the mouse cursor to the games default one
Window.set_cursor("gui/cursors/mouse_cursor")
```

#### See also
[Stingray Docs: Window.set_cursor](https://help.autodesk.com/cloudhelp/ENU/Stingray-Help/lua_ref/obj_stingray_Window.html#sig_stingray_Window_set__cursor)