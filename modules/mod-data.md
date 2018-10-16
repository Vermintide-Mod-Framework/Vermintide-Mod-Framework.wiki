# Mod data

The mod data is defined when the mod is created with [`new_mod`](modules/globals.md#new_mod). It cannot be changed afterwards. The mod data file is a Lua script that returns a table.


<!--========================================================================-->
## Properties

<!--========================================================================-->
### `name`
+ Type: _[string]_
+ Default: `mod_name`

Readable mod name. This is the name that will be displayed to the user.

<!--========================================================================-->
### `description`
+ Type: _[string]_
+ Default: `nil`

Mod description.


<!--========================================================================-->
### `is_togglable`
+ Type: _[boolean]_
+ Default: `false`

Is this mod toggable on and off?


<!--========================================================================-->
### `is_mutator`
+ Type: _[boolean]_
+ Default: `false`

Is this mod a mutator?

Mutators are always [toggable](#is_togglable)


<!--========================================================================-->
### `mutator_settings`
+ Type: _[table]_
+ Default: `{}`

Mod name.

See [Mutaros](modules/mutators.md#mutator-settings)


<!--========================================================================-->
### `options`
+ Type: _[table]_
+ Default: `{}`

Mod name.

See [Widgets](modules/widgets.md)


<!--========================================================================-->
### `allow_rehooking`
+ Type: _[boolean]_
+ Default: `false`

When this setting is set to `true`, the mod is allowed to replace a hook by hooking into it again.


<!--========================================================================-->
## Accessor functions

Some methods are provided to get the mod data from other files.

<!--========================================================================-->
### `VMFMod:get_name`
+ **Return type:** _[string]_

The internal name of the mod.


<!--========================================================================-->
### `VMFMod:get_readable_name`
+ **Return type:** _[string]_

Returns the mod name defined in its `mod_data`, or its internal name otherwise


<!--========================================================================-->
### `VMFMod:get_description`
+ **Return type:** _[string]_

Returns the mod description defined in its `mod_data`, or its internal name otherwise.


<!--========================================================================-->
### `VMFMod:is_enabled`
+ **Return type:** _[boolean]_

Returns `true` if the mod is currently is enabled. This will always return `true` for non-togglable mods.


<!--========================================================================-->
### `VMFMod:get_internal_data`
Universal function for retrieving any internal mod data.

!> **Returned table values are read-only.** The behaviour of VMF when a value is modified is undefined.

Possible entry names:
`name`,
[`readable_name`](#name),
[`description`](#description),
[`is_togglable`](#is_togglable),
`is_enabled`,
[`is_mutator`](#is_mutator),
[`mutator_config`](#mutator_config),
[`allow_rehooking`](#allow_rehooking).


**Parameters**

+ `key` _[string]_ Data entry name.

**Returns**

Associated value.


<!--========================================================================-->
## Example

```lua
-- FILE: ./scripts/mods/my_mod/my_mod_data.lua
local mod = get_mod("my_mod")
return {
    name = mod:localize("mod_name"),
    description = mod:localize("mod_description"),
    is_togglable = true,
}
```
