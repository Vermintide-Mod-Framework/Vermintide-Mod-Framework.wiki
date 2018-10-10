# Commands

This module makes it easy to create custom chat commands.

Chat commands are commands that the user can execute by typing into the chat window.
They are prefixed by a slash (`'/'`) character to distinguish them from regular messages.

!> **When a toggable mod is disabled, all of its commands are disabled.** If this isn't desirable, you can re-enable them inside [`on_disabled`](modules/events.md#on_disabled).


<!--========================================================================-->
## `VMFMod:command`
Adds a new chat command.

It is recommended that you [localize](modules/localization.md) the command description.

**Parameters**

+ `command_name` _[string]_ Command name, without the leading `/`.
  Should contain only `[a-z, A-Z, 0-9, _]` characters.
+ `command_description` _[string]_ Short command description.
+ `command_function` _[function]_ Command handler.
  + `...` _[string]_ Command arguments.


<!--========================================================================-->
## `VMFMod:command_remove`
Removes a chat command registered by this mod.

**Parameters**

+ `command_name` _[string]_ Command name.


<!--========================================================================-->
## `VMFMod:command_disable`
Disables a chat command registered by this mod.

Disabling is similar to remove in that in won't appear in the auto-completion list.
But it is slightly faster to re-enable it.

**Parameters**

+ `command_name` _[string]_ Command name.


<!--========================================================================-->
## `VMFMod:command_enable`
Re-enables a disabled chat command registered by this mod.

**Parameters**

+ `command_name` _[string]_ Command name.


<!--========================================================================-->
## `VMFMod:remove_all_commands`
Removes all commands registered by this mod.

This is equivalent to calling [`command_remove`](#VMFModcommand_remove) on all commands registered by this mod.


<!--========================================================================-->
## `VMFMod:disable_all_commands`
Disables all commands registered by this mod.

This is equivalent to calling [`command_disable`](#VMFModcommand_disable) on all commands registered by this mod.


<!--========================================================================-->
## `VMFMod:enable_all_commands`
Re-enables all disabled chat commands registered by this mod.

This is equivalent to calling [`command_enable`](#VMFModcommand_enable) on all commands registered by this mod.
