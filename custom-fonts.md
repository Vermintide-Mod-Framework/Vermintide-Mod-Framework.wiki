# Using custom fonts

## Prerequisites
- An .otf or .ttf font file
- The Slug demo executable provided at [sluglibrary.com](https://sluglibrary.com/) ([archive](https://web.archive.org/web/20201108011212/http://sluglibrary.com/))

## Generating the .slug file
Using the `slugfont.exe` found in the `SlugDemo\Fonts` directory of the Slug demo download convert your .otf or .ttf file into a .slug file
```sh
./slugfont.exe [path to your font] -o [path to output .slug]
```

## Using the font in your mod

1. Ensure the SDK is bundling your font by adding it to your .package file

```
slug = [
  "path/to/MyFont"
]
```
2. Use the path to your slug file as the font_material argument to UIRenderer.draw_text, e.g.

```lua
local text = "Hello, world!"
local font_material = "path/to/MyFont"
local font_size = 16
local font = nil -- note that this argument is unused
local position = Vector3(0, 0, 0)
local color = Color(1, 1, 1)

UIRenderer.draw_text(ui_renderer, text, font_material, font_size, font, position, color)
```
