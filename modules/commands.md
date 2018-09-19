# Commands

This module makes it easy to define custom chat commands.


<!--========================================================================-->
## `VMFMod:command`
Adds a new chat command.

Whenever the user types the specified command, it will be executed. It is recommended that you [localize](modules/localization.md) the command description.

**Parameters**

+ `command_name` _[string]_ Command name, without the leading `/`. Should contain only `[a-z, A-Z, 0-9, _]` characters
+ `command_description` _[string]_ Short command description.
+ `command_function` _[function]_ Command callback.
  + `...` _[string]_ Command arguments.


<!--========================================================================-->
## `VMFMod:command_remove`
Removes a chat command.

**Parameters**

+ `command_name` _[string]_ Command name.


<!--========================================================================-->
## `VMFMod:command_disable`
Disables a chat command.

**Parameters**

+ `command_name` _[string]_ Command name.


<!--========================================================================-->
## `VMFMod:command_enable`
Re-enables a disabled chat command.

**Parameters**

+ `command_name` _[string]_ Command name.


<!--========================================================================-->
## `VMFMod:remove_all_commands`
Removes all commands registered by this mod.


<!--========================================================================-->
## `VMFMod:disable_all_commands`
Disables all commands registered by this mod.


<!--========================================================================-->
## `VMFMod:enable_all_commands`
Re-enables all disabled chat commands registered by this mod.


<!--========================================================================-->
## `vmf.get_commands.list`
Returns a table with command data entries whose name contains `name_contains`. If `exact_match` is set to true, it will return a table with only one command whose names fully matches the string.

**Parameters**

+ `name_contains` _[string]_

**Returns**

A table with the matching commands. Can be empty if tehre are no matches.


<!--========================================================================-->
## `vmf.run_command`
Safely executes a chat command, as if the user had written it.

**Parameters**

+ `command_name` _[string]_ Command name.
+ `[...]` _[string*]_ Arguments to the command.
