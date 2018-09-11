We don't yet have proper documentation, but you can use **[this API cheatsheet](https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Framework/wiki/API-Cheatsheet)** and **[other modders' creations](https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Framework/wiki/Useful-Links#mod-collections)** as useful references for the time being.

If you have other questions, feel free to bring them to our **[Vermintide Modders'](https://discord.gg/3G9cMw3)** Discord group.

_**DOCUMENTATION WORKING DRAFT**_

# Function index
+ Global
  + [new_mod](#new_mod)
  + [get_mod](#get_mod)
+ VMFMod
  + [mod:localize](#mod_localize)
  + [mod:get_name](#mod_get_name)
  + [mod:get_readable_name](#mod_get_readable_name)
  + [mod:get_description](#mod_get_description)
  + [mod:is_enabled](#mod_is_enabled)
  + [mod:is_togglable](#mod_is_togglable)
  + [mod:is_mutator](#mod_is_mutator)
  + [mod:chat_broadcast](#mod_chat_broadcast)
  + [mod:chat_whisper](#mod_chat_whisper)

# Global

## new_mod
Create and register a new VMF-based mod.

### Parameters
+ **mod_name** (type: string): System mod name. Should be globally unique for all mods.
+ **mod_resources** (type: table): Mod resources locations. Paths must have their extension (eg, `.lua`) stripped.
  + **mod_data** (type: string): Mod definition path.
  + **mod_localization** (type: string): Mod localization path.
  + **mod_script** (type: string): Mod entrypoint path.

### Aditional information
#### Mod data
This file must return a table that contains the following information:

+ **name** (type: string): Readable mod name.
+ **description** (type: string):  Mod description.
+ **is_togglable** (type: boolean): Can the mod can be enabled/disabled?
+ **is_mutator** (type: boolean): Is the mod a mutator?
+ **mutator_settings** (type: table): Mutator-specific settings (only if it's a mutator).
  + **dice** (type: table):
    + **grims** (type: number): Extra grims added at level completion.
    + **tomes** (type: number): Extra tomes added at level completion.
    + **bonus** (type: number): Extra bonus added at level completion.
  + **short_title** (type: string): Short title shown in the scoreboard tab.
  + **title_placement** (type: string) Either `"before"` or `"after"`.
  + **difficulty_levels** (type: table): A list of compatible difficulties (eg, `"harder"`).
  + **incompatible_with_all** (type: boolean): Is it incompatible with ALL other mutators?
  + **compatible_with_all** (type: boolean): Is it compatible with ALL other mutators?
  + **incompatible_with** (type: table): Blacklist of mutators it's incompatible with.
  + **compatible_with** (type: table): Whitelist of mutators it's compatible with.
  + **enable_before_these** (type: table): List of mutators that must be enabled after this one.
  + **enable_after_these** (type: table): List of mutators that must be enabled before this one.
+ **allow_rehooking** (type: boolean): 
+ **options_widgets** (type: table): List of option widget descriptions (being refactored, no documentation yet).
+ **custom_gui_textures** (type: table): 
  + **textures** (type: table)
  + **atlases** (type: table)
  + **ui_renderer_injections** (type: table)


#### Mod localization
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

#### Mod script
The main entrypoint

### Example
```lua
-- my_mod.mod
new_mod("my_mod", {
    mod_script       = "scripts/mods/my_mod/my_mod",
    mod_data         = "scripts/mods/my_mod/my_mod_data",
    mod_localization = "scripts/mods/my_mod/my_mod_localization",
})
```

<!--------------------------------------------------------------------------------------->

## get_mod
Get a VMF-based mod instance.

### Parameters
+ **mod_name** (type: string): System mod name.

### Returns
The mod instance, or `nil` if it doesn't exist.

<!--------------------------------------------------------------------------------------->

## mod:localize
Returns a localized version of a string, optionally formatting its variable number of arguments following the same rules as the `printf` family of standard C functions.
See [string.format](https://www.lua.org/manual/5.1/manual.html#pdf-string.format) in the standard Lua libraries for more information on how the formatting works.

### Parameters
+ **text_id** (type: string): Localization text id.
+ **...** (type: string): Parameters used in the formatting.

### Returns
The formatted localized string with given `text_id` or a string containing an error message.

<!--------------------------------------------------------------------------------------->

## mod:pcall
Safely executes a function with the given arguments.
Errors are written to the error log (see [mod:error](#mod_error), which is also shown in chat by default.

### Parameters
+ **exec_function** (type: function): Function that should be safely executed
+ **...**:  Parameters that will be passed to `exec_function`

## Returns
+ A boolean indicating success or lack thereof.
+ Values returned by **exec_function**.

<!--------------------------------------------------------------------------------------->

## mod:dofile
Safely executes a file. The path must have their extension (eg, `.lua`) stripped.

### Parameters
+ **script_path** (type: string): Path to the script WITHOUT the `.lua` extension.

### Returns
The values returned by **exec_function**.

<!--------------------------------------------------------------------------------------->

## mod.update
Callback executed every game tick.

### Parameters
+ **dt** (type: number): Time elapsed since the last 'update' call, measured in seconds.

<!--------------------------------------------------------------------------------------->

## mod.on_unload
Callback executed when the mod is unloaded.
This can happen when the game exits or the mods are reloaded.

### Parameters
+ **exit_game** (type: boolean): True if the game is exiting.

<!--------------------------------------------------------------------------------------->

## mod.on_game_state_changed
Callback executed when the game state changes.

### Parameters
+ **status** (type: string): `"enter"` or `"exit"`
+ **state_name** (type: string): New state. Usually one of the following:
  + `"StateSplashScreen"`: Initial loading and splash screens.
  + `"StateLoading"`: Loading screen.
  + `"StateInGame"`: In game.
  + `"StateDemoEnd"`: Special state after a `GameModeDemo` ends.

<!--------------------------------------------------------------------------------------->

## mod.on_setting_changed
Callback executed when a setting is changed.
This can happen

### Parameters
+ **setting_name** (type: string): Name of the setting that was changed.

<!--------------------------------------------------------------------------------------->

## mod.on_enabled
Callback executed when the mod is enabled.

### Parameters
+ **initial_call**

<!--------------------------------------------------------------------------------------->

## mod.on_disabled
### Parameters
+ **initial_call**

<!--------------------------------------------------------------------------------------->

## mod.on_user_joined
Callback executed when a player with the same mod joins the game. This event will ONLY be called for mods which have registered a network call.

### Parameters
+ **player** (type: Player): Joining player.

<!--------------------------------------------------------------------------------------->

## mod.on_user_left
Callback executed when a player with the same mod leaves the game. This event will ONLY be called for mods which have registered a network call.

### Parameters
+ **player** (type: Player): Leaving player.

<!--------------------------------------------------------------------------------------->

## mod.on_all_mods_loaded
Callback executed when VMF finishes loading all mods.

<!--------------------------------------------------------------------------------------->

### mod:echo(message, ...)
Writes a message to the echo stream, optionally formatting its variable number of arguments following the same rules as the `printf` family of standard C functions.
See [string.format](https://www.lua.org/manual/5.1/manual.html#pdf-string.format) in the standard Lua libraries for more information on how the formatting works.
Whether the message is written to the log file, chat, none or both is controlled in the VMF options menu.

### Parameters
+ **message** (type: string): Output text.
+ **...** (type: string): Parameters used in the formatting.

<!--------------------------------------------------------------------------------------->

### mod:error(message, ...)
See [mod:echo](#mod_echo)

### mod:warning(message, ...)
See [mod:echo](#mod_echo)

### mod:info(message, ...)
See [mod:echo](#mod_echo)

### mod:debug(message, ...)
See [mod:echo](#mod_echo)

<!--------------------------------------------------------------------------------------->

## mod:set
Assigns a value to a mod setting.

*NOTE*: If the setting is used in an _option_-type widget, make sure the value is valid.

### Parameters
+ **setting_name** (type: string): Name.
+ **setting_value** (type: anything): Setting value (can be any SJSON serializable format)
+ **notify_mod** (type: bool): If true, `mod.on_setting_changed` is called.

<!--------------------------------------------------------------------------------------->

## mod:get
Returns the value of a mod setting.
Don't call this method for table settings very frequently, because tables are cloned on every call.

### Parameters
* setting_name [string]: setting name (can contain any characters lua-string can)

<!--------------------------------------------------------------------------------------->

## mod:hook
Add a handler to the method's chain.

Allows hooking to a function, allowing your handler to replace the function in the stack, and control its execution. All hooks on the same function will be part of a chain, with the original function at the end. Your handler has to call the next function in the chain manually.
The chain of event is determined by mod load order.

Togglable mods

### Parameters
+ **obj** (type: table)
+ **method** (type: string)
+ **handler** (type: function)
  + **func**:
  + **...**:

<!--------------------------------------------------------------------------------------->

## mod:hook_safe
Provides a callback after a function is called.
You have no control over the execution of the original function, nor can you change its return values, making it much safer to use. The handler is never given the a "func" parameter. These will always be executed AFTER the original function and the hook chain.

### Parameters

+ **obj** (type: table)
+ **method** (type: string)
+ **handler** (type: function)
  + **...**:

<!--------------------------------------------------------------------------------------->

## mod:hook_origin
Allows you to directly hook a function, replacing it. The original function will never be called.
-- This hook will not be part of the hook chain proper, instead taking the place of the original function.
-- This is similar to :back functionality that was sparsely used in old V1 mods.
-- The handler is never given the a "func" parameter.
-- There is a limit of a single origin hook for any given function.
-- This should only be used as a last resort due to its limitations and its potential to break the game if not careful.

### Parameters
+ **obj** (type: table)
+ **method** (type: string)
+ **handler** (type: function)
  + **...**:

<!--------------------------------------------------------------------------------------->

## mod:hook_remove(hooked_function_name)

## mod:hook_disable(hooked_function_name)

## mod:hook_enable(hooked_function_name)

## mod:remove_all_hooks()

## mod:disable_all_hooks()

## mod:enable_all_hooks()

<!--------------------------------------------------------------------------------------->

## mod:chat_broadcast
Send a chat message to all players in a lobby.

### Parameters
+ **message** (type: string)


## mod:chat_whisper
Send a chat message to a specific player. Only the host can use this method.

### Parameters
+ **peer_id** (type: string): Cannot be the id of the host.
+ **message** (type: string)

<!--------------------------------------------------------------------------------------->

### mod:command(command_name, command_description, command_function)

### mod:command_remove(command_name)

### mod:command_disable(command_name)

### mod:command_enable(command_name)

### mod:remove_all_commands()

### mod:disable_all_commands()

### mod:enable_all_commands()

<!--------------------------------------------------------------------------------------->

### mod:network_register(rpc_name, rpc_function)

### mod:network_send(rpc_name, recipient, ...)

<!--------------------------------------------------------------------------------------->

### mod:persistent_table
Returns a persistent (through a mod manager reload, but not a game restart) table. After a table has been initialized under the given name, the existing table will be returned by future calls without recreation.

### Parameters
+ **table_name** (type: string): Alias of the table in persistent table storage
+ **default_table** (type: table): An existing table can be provided to seed the persistent table with initial values

### Returns
The persistent table or `nil` if it doesn't exist.

<!--------------------------------------------------------------------------------------->

## mod:custom_textures
### Parameters
+ **...**

<!--------------------------------------------------------------------------------------->

## mod:custom_atlas
### Parameters
+ **material_settings_file** (type: string)
+ **material_name** (type: string)
+ **masked_material_name** (type: string)
+ **point_sample_material_name** (type: string)
+ **masked_point_sample_material_name** (type: string)
+ **saturated_material_name** (type: string)

<!--------------------------------------------------------------------------------------->

## mod:inject_materials
### Parameters
+ **ui_renderer_creator**
+ **...**

<!--------------------------------------------------------------------------------------->

## mod:register_new_view
### Parameters
+ **new_view_data**

<!--------------------------------------------------------------------------------------->

## mod:dump
### Parameters
+ **dumped_object**
+ **dumped_object_name**
+ **max_depth**

<!--------------------------------------------------------------------------------------->

## mod:dump_to_file
**ALIAS**: `dtf`
### Parameters
+ **dumped_object**
+ **object_name**
+ **max_depth**

<!--------------------------------------------------------------------------------------->


## mod:get_name

<!--------------------------------------------------------------------------------------->


## mod:get_readable_name
<!-- @BI: This seems to be the same as `mod_data.name`. Is this historical? -->

<!--------------------------------------------------------------------------------------->


## mod:get_description

<!--------------------------------------------------------------------------------------->


## mod:is_enabled

<!--------------------------------------------------------------------------------------->


## mod:is_togglable

<!--------------------------------------------------------------------------------------->

## mod:is_mutator
