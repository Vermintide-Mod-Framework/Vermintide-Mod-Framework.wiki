# Globals

These objects are added to the global environment.


<!--========================================================================-->
## `new_mod`
Creates and registers a new VMF-based mod.

**Parameters**

+ `mod_name` _[string]_ System mod name. Should be globally unique.
+ `mod_resources` _[table]_ Mod resources locations. Paths must have their extension (eg, `.lua`) stripped.
  + `mod_data` _[string]_ Mod definition file path.
  + `mod_localization` _[string]_ Mod localization file path.
  + `mod_script` _[string]_ Mod entrypoint file path.



<!--========================================================================-->
## `get_mod`
Get a VMF-based mod instance.

**Parameters**

+ `mod_name` _[string]_ System mod name.

**Returns**

The mod instance, or `nil` if it doesn't exist.


<!--========================================================================-->
## `VT1`
+ Type: `boolean`

A global flag that is set to `true` if the game is Vermintide 1 and `false` otherwise.
