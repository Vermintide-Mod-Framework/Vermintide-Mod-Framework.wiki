# Globals

These functions are added to the global environment.

## `new_mod`
Create and register a new VMF-based mod.

**Parameters**

+ `mod_name` _[string]_ System mod name. Should be globally unique for all mods.
+ `mod_resources` _[table]_ Mod resources locations. Paths must have their extension (eg, `.lua`) stripped.
  + `mod_data` _[string]_ Mod definition path.
  + `mod_localization` _[string]_ Mod localization path.
  + `mod_script` _[string]_ Mod entrypoint path.


<!--========================================================================-->

## get_mod
Get a VMF-based mod instance.

**Parameters**

+ `mod_name` _[string]_ System mod name.

**Returns**

The mod instance, or `nil` if it doesn't exist.

<!--========================================================================-->
