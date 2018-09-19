# Localization

VMF provides some utilities to assist with mod localization.

The language code used to localize is set from the game launcher, and read from the `language_id` user setting:

```lua
Application.user_setting("language_id")
```

These are the valid language codes:

| Language              | Code      |
| --------------------- | --------- |
| English               | `en`      |
| French                | `fr`      |
| German                | `de`      |
| Spanish               | `es`      |
| Russian               | `ru`      |
| Portuguese (Brazil)   | `br-pt`   |
| Italian               | `it`      |
| Polish                | `pl`      |


<!--========================================================================-->
## `VMFMod:localize`
Returns a localized version of a string, optionally formatting its variable number of arguments following the same rules as the `printf` family of standard C functions.
See [string.format](https://www.lua.org/manual/5.1/manual.html#pdf-string.format) in the standard Lua libraries for more information on how the formatting works.

**Parameters**

+ `text_id` _[string]_ Localization text id.
+ `...` _[string]_ Parameters used in the formatting.

**Returns**

A formatted localized string, or a string containing an error message. If the `text_id` isn't found in the localization file, a string containing the `text_id` angled brackets is returned.


<!--========================================================================-->
## Mod localization file
When creating a mod through [`new_mod`](modules/globals.md#new_mod), a localizations file can be defined. This file, when loaded, returns a table of localization definitions in the following form:

```lua
return {
    mod_description = {
        en = "This is my awesome mod!",
        fr = "Voulez-vous coucher avec moi?",
    },
}
```

For each key (eg, `mod_description`), it associates a table of pairs of language codes and localized strings.
