# Localization

VMF provides some utilities to assist with mod localization.

The language code used to localize is set from the game launcher and stored in the `language_id` user setting:

```lua
local locale_code = Application.user_setting("language_id")
```

These are the valid locale codes:

| Language              | Code      |
| -                     | -         |
| Chinese (VT2 only)    | `pl`      |
| English               | `en`      |
| French                | `fr`      |
| German                | `de`      |
| Italian               | `it`      |
| Polish                | `pl`      |
| Portuguese (Brazil)   | `br-pt`   |
| Russian               | `ru`      |
| Spanish               | `es`      |
| Polish                | `pl`      |


<!--========================================================================-->
## Functions


<!--========================================================================-->
### `VMFMod:localize`
Returns a localized version of a string, with optional formatting.

The formatting follows the same rules as the `printf` family of standard C functions.
See [string.format](https://www.lua.org/manual/5.1/manual.html#pdf-string.format) in the standard Lua libraries for more information on how the formatting works.

**Parameters**

+ `text_id` _[string]_ Localization text id.
+ `...` _[string]_ Parameters used in the formatting.

**Returns**

A formatted localized string, or a string containing an error message. If the `text_id` wasn't found, it is wrapped in angled brackets and returned (eg, `<text_id>`).


<!--========================================================================-->
## Mod localization file
The localization file is defined when the mod is created with [`new_mod`](modules/globals.md#new_mod). It cannot be changed afterwards. The localization file is a Lua script that returns a table of localization definitions:

```lua
return {
    mod_description = {
        en = "This is my awesome mod!",
        fr = "Voulez-vous coucher avec moi?",
    },
    --[[ ... ]]
}
```

