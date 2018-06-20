Mod Managing, Initializing and Localization sections are outdated.

# Mod Managing

```lua
new_mod(mod_name)
```

Creates the new mod instance and returns it.

+ `mod_name` *[string]* - System mod name. Should be unique for all the mods  

+ Returns: *[mod_instance]*





```lua
get_mod(mod_name)  
```

Returns already created mod instance or [nil] if the mod hasn't been created yet.

+ `mod_name` *[string]* - System mod name. Should be unique for all the mods  

+ Returns: *[mod_instance]* / *[nil]*

# Initializing

```lua
mod:initialize(script_path)
```
Runs the main mod script. Can be called only once. If the mod is togglable, events `on_enabled` or `on_disabled` will be called for the mod after finishing script execution.  

+ `script_path` *[string]* - Path to the main mod script.  

```lua  
mod:initialize_data(mod_data)
```

Initializes mod data:  

1. Mod name
2. Mod description
3. Whether the mod is togglable or not (can be disabled and enabled)
4. Options widgets
5. Default values for settings if are initialized for the first time (based on options widgets)
6. Whether the mod is mutator or not (i.e. affects other players' experience)
7. Mutator settings (if the mod is mutator)

+ `mod_data` *[table]* - Definitions with all the mod data. Example:  

  ```lua
  local mod_data = {}
  mod_data.name = "Mod Name" -- Readable mod name
  mod_data.description = "Mod description" -- Readable mod description
  mod_data.is_togglable = true -- If the mod can be enabled/disabled
  mod_data.is_mutator = true -- If the mod is mutator
  mod_data.mutator_settings = { -- Extra settings for mutator
      ...
  }
  mod_data.options_widgets = { -- Widgets in the options menu
    ...
  }
  mod:initialize_data(mod_data)

  ```
  All the fields are optional.

# Localization

```lua
mod:localization(path)
```

Loads localization file for current mod. Should be called only once.

+ `path` *[string]* - Path to the localization file

```lua
mod:localize(text_id, ...)
```

Returns formatted localized string with given `text_id` or "<text_id>" string if if wasn't found.

+ `text_id` *[string]* - Path to the localization file
+ `...` - parameters that will be passed to string formatter
+ Returns: *[string]*


# Core Functions

```lua
mod:pcall(exec_function, ...)
```

Safely executes given function and shows the error in the chat in case of failure.

+ `exec_function` *[function]* - Function that should be safely executed
+ `...` - parameters that will be passed to `exec_function`
+ Returns: (all the variables that `exec_function` returns)

```lua
mod:dofile(script_path)
```

Loads script with given path and safely executes it.

+ `script_path` *[string]* - Path to the script
+ Returns: (all the variables that `exec_function` returns)

# Events

```lua
mod.update(dt)
```
```lua
mod.on_unload(exit_game)
```
```lua
mod.on_game_state_changed(status, state_name)
```
```lua
mod.on_setting_changed(setting_name)
```
```lua
mod.on_enabled(initial_call)
```
```lua
mod.on_disabled(initial_call)
```
```lua
mod.on_user_joined(player)
```
```lua
mod.on_user_left(player)
```
```lua
mod.on_all_mods_loaded()
```
# Chat and Logging

```lua
mod:echo(message, ...)
```
```lua
mod:error(message, ...)
```
```lua
mod:warning(message, ...)
```
```lua
mod:info(message, ...)
```
```lua
mod:debug(message, ...)
```

# Settings

```lua
mod:set(setting_name, setting_value, call_setting_changed_event)
```
```lua
mod:get(setting_name)
```

# Hooking

```lua
mod:hook(hooked_function_name, hook_function)
```
```lua
mod:hook_remove(hooked_function_name)
```
```lua
mod:hook_disable(hooked_function_name)
```
```lua
mod:hook_enable(hooked_function_name)
```
```lua
mod:remove_all_hooks()
```
```lua
mod:disable_all_hooks()
```
```lua
mod:enable_all_hooks()
```

# Commands


```lua
mod:command(command_name, command_description, command_function)
```
```lua
mod:command_remove(command_name)
```
```lua
mod:command_disable(command_name)
```
```lua
mod:command_enable(command_name)
```
```lua
mod:remove_all_commands()
```
```lua
mod:disable_all_commands()
```
```lua
mod:enable_all_commands()
```

# Network

```lua
mod:network_register(rpc_name, rpc_function)
```
```lua
mod:network_send(rpc_name, recipient, ...)
```

# Persistent Tables

```lua
mod:persistent_table(table_name, default_table)
```

Returns a persistent (through a mod manager reload, but not a game restart) table. After a table has been initialized under the given name, the existing table will be returned by future calls without recreation.

+ `table_name` *[string]* - Alias of the table in persistent table storage

+ `default_table` *[table]* - An existing table can be provided to seed the persistent table with initial values

+ Returns: *[table]*

# Custom Textures

```lua
mod:custom_textures(...)
```
```lua
mod:custom_atlas(material_settings_file, material_name, masked_material_name, point_sample_material_name, masked_point_sample_material_name, saturated_material_name)
```
```lua
mod:inject_materials(ui_renderer_creator, ...)
```

# Custom Menus

```lua
mod:register_new_view(new_view_data)
```

# Debug

```lua
mod:dump(dumped_object, dumped_object_name, max_depth)
```
```lua
mod:dump_to_file(dumped_object, object_name, max_depth)
```
or
```lua
mod:dtf(dumped_object, object_name, max_depth)
```

# Mod Data

```lua
mod:get_name()
```
```lua
mod:get_readable_name()
```
```lua
mod:get_description()
```
```lua
mod:is_enabled()
```
```lua
mod:is_togglable()
```
```lua
mod:is_mutator()
```

# Miscellaneous

```lua
mod:chat_broadcast(message)
```
```lua
mod:chat_whisper(peer_id, message)
```