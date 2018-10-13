# Globals

These objects are added to the global environment.


<!--========================================================================-->
## Functions


<!--========================================================================-->
### `new_mod`
Creates and registers a new VMF-based mod.

**Parameters**

+ `mod_name` _[string]_ System mod name. Should be globally unique.
+ `mod_resources` _[table]_ Mod resources locations, with their `.lua` extensions stripped.
  + `mod_data` _[string?]_ Mod definition file path. See [Mod data](modules/mod-data.md).
  + `mod_localization` _[string?]_ Mod localization file path. See [Localization](modules/localization.md).
  + `mod_script` _[string]_ Mod entrypoint file path.


<!--========================================================================-->
### `get_mod`
Get a VMF-based mod instance.

**Parameters**

+ `mod_name` _[string]_ System mod name.

**Returns**

The mod instance, or `nil` if it doesn't exist.


<!--========================================================================-->
## Properties

<!--========================================================================-->
### `VT1`
+ Type: _[boolean]_

A global flag that is set to `true` if the game is Vermintide 1, or `false` otherwise.
