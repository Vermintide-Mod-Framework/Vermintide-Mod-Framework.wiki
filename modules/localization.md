# Localization

VMF provides some utilities to localizing your mod.

## Mod localization
A file that when loaded returns a table of localization definitions. For each key, it assigns

For example:

```lua
return {
    mod_description = {
        en = "This is my awesome mod!",
        fr = "Voulez-vous coucher avec moi?",
    },
}

```



<!--========================================================================-->

## `VMFMod:localize`
Returns a localized version of a string, optionally formatting its variable number of arguments following the same rules as the `printf` family of standard C functions.
See [string.format](https://www.lua.org/manual/5.1/manual.html#pdf-string.format) in the standard Lua libraries for more information on how the formatting works.

**Parameters**

+ `text_id` _[string]_ Localization text id.
+ `...` _[string]_ Parameters used in the formatting.

**Returns**

The formatted localized string with given `text_id` or a string containing an error message.

