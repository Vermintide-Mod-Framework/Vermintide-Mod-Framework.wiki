# Commands

A mod can define chat commands. Whenever the user types them into the chat, they will fire.


<!--========================================================================-->
## `VMFMod:command`
Adds a new chat command.

Whenever the user types the specified command, it will be executed. It is recommended that you [localize](modules/localization.md) the command description.

**Parameters**

+ `command_name` _[string]_ Command name, withot the leading `/`.
+ `command_description` _[string]_ Short command description.
+ `command_function` _[function]_ Command callback.
  + `...` _[string*]_ Arguments to the command.


<!--========================================================================-->
## `VMFMod:command_remove`
Removes a chat command.

**Parameters**

+ `command_name` _[string]_


<!--========================================================================-->
## `VMFMod:command_disable`
Disables a chat command.

**Parameters**

+ `command_name` _[string]_

<!--========================================================================-->
## `VMFMod:command_enable`
Reenables a disabled chat command.

**Parameters**

+ `command_name` _[string]_


<!--========================================================================-->
## `VMFMod:remove_all_commands`
Removes all commands.


<!--========================================================================-->
## `VMFMod:disable_all_commands`
Disables all commands.


<!--========================================================================-->
## `VMFMod:enable_all_commands`
Re-enables all disabled chat commands.
