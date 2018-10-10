# Miscellaneous

Here are the things that didn't fit elsewhere.


<!--========================================================================-->
## `VMFMod:pcall`
Execute a function in a protected context.

A common idiom is to pass an anonymous function that does risky things:

```lua
mod:pcall(function()
    -- Do risky things in here
    local a = 1 + nil
end)

mod:pcall(unsafe_operation, "arg1", "arg2", 3, "etc")
```


**Parameters**

+ `func` _[function]_ Function.
+ `...` _[any]_ Arguments to the function.

**Returns**

+ `...` _[any]_ Return values of the function.


<!--========================================================================-->
## `VMFMod:dofile`
Safely executes a file.

This is similar to calling `loadfile` and then `pcall` on the loaded chunk.

**Parameters**

+ `file_path` _[string]_ Path to the file.

**Returns**

+ `...` _[any]_ Values returned by the file.


<!--========================================================================-->
## `VMFMod:persistent_table`
Create a table that will persist between mod reloads.

This function will create a table (or will use the one passed as the `default_table` argument) and then return this table on the first call. After that, it will just pass already created table without recreating it. It will continue returning already created table even after mods reloading.
Note that the table name is specific to the mod. Two different mods can have a table with the same name.

!> **The default value is NOT copied.**

**Parameters**

+ `table_name` _[string]_ Table identifier.
+ `default_table` _[table]_ Default table.

**Returns**

The persistent table, default table or a new empty table.


<!--========================================================================-->
## `VMFMod:dump`
Dumps a table to the console.

**Arguments**

+ `dumped_object` _[table]_
+ `dumped_object_name` _[string?]_
+ `max_depth` _[number]_

<!--========================================================================-->
## `VMFMod:dump_to_file`
+ **Alias:** `VMFMod:dtf`

Dumps a table to a file.

**Arguments**

+ `dumped_object` _[table]_
+ `object_name` _[string?]_
+ `max_depth` _[number]_


<!--========================================================================-->
## `VMFMod:get_name`
+ **Return type:** _[string]_

A _[string]_ holding the internal name of the mod.


<!--========================================================================-->
## `VMFMod:get_readable_name`
+ **Return type:** _[string]_

Returns the mod name defined in its `mod_data`, or its internal name otherwise


<!--========================================================================-->
## `VMFMod:get_description`
+ **Return type:** _[string]_

Returns the mod description defined in its `mod_data`, or its internal name otherwise.


<!--========================================================================-->
## `VMFMod:is_enabled`
+ **Return type:** _[boolean]_

Returns `true` if the mod is currently is enabled. This will always return `true` for non-togglable mods.


<!--========================================================================-->
## `VMFMod:get_internal_data`
Universal function for retrieving any internal mod data.

!> **Returned table values are read-only.** The behaviour of VMF when a value is modified is undefined.

Possible entry names:

| Key               | Description                           |
| -                 | -                                     |
| `name`            | System mod name                       |
| `readable_name`   | Readable mod name                     |
| `description`     | Mod description                       |
| `is_togglable`    | If the mod can be disabled/enabled    |
| `is_enabled`      | If the mod is curently enabled        |
| `is_mutator`      | If the mod is a mutator               |
| `mutator_config`  | Mutator config                        |

**Parameters**

+ `key` _[string]_ Data entry name.

**Returns**

Associated value.


<!--========================================================================-->
# `VMFMod:keybind`
This method isn't documented yet. Stay tuned.

**Parameters**

+ `setting_name` _[string]_
+ `action_name` _[string]_
+ `keys` _[?]_
