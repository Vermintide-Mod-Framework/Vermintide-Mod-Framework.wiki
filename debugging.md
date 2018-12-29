# Debugging

VMF provides some methods to assist with the debugging of mods.

<!--========================================================================-->
## Functions

<!--========================================================================-->
### `VMFMod:persistent_table`
Create a table that will persist between mod reloads.

The first time this function is called in a session, it will create a table or return the one received as default.
Subsequent calls within the same session will return the same table, even after a mod reload.

+ **The table is not stored between game sessions.** To store data between sessions, see [Settings](settings.md).
+ **The default value is not copied.** If a copy is required, you can use `table.clone`.
+ **Persistent tables are namespaced.** Two different mods can have a table with the same name.

**Parameters**

+ `table_name` _[string]_ Table identifier.
+ `default_table` _[table?]_ Default table.

**Returns**

The persistent table if it exists, otherwise the default table. If this is nil, an empty table is returned.


<!--========================================================================-->
### `VMFMod:dump`
Dumps a table to the game log. It can be effectively used with the developer console to examine some table's contents in real time.

!> **There are no checks for cycles.** If the table contains a cycle, the game will hang.

**Parameters**

+ `dumped_object` _[table]_ Table to inspect.
+ `dumped_object_name` _[string?]_ Optional string with the table name.
+ `max_depth` _[number]_ How many levels of nested tables will be dumped.

<!--========================================================================-->
### `VMFMod:dump_to_file`
+ **Alias:** `VMFMod:dtf`

Dumps a table to a JSON file.

!> **This method is currently broken in Vermintide 2, because writing to files was stripped.**

**Parameters**

+ `dumped_object` _[table]_ Table to inspect.
+ `object_name` _[string]_ Name of the file without the extension.
+ `max_depth` _[number]_ How many levels of nested tables will be dumped.

<!--========================================================================-->
### `VMFMod:keybind`
Bind a key without the need for a widget.

!> **Deprecated.** This function will be removed in a future release of VMF. Do not use it.

**Parameters**

+ `setting_name` _[string]_ Name of a keybind setting.
+ `action_name` _[string]_ Name of a function defined in the `mod` instance.
+ `keys` _[table]_ Keybind table. See the [Keybind widget](widgets.md#keybind).

For example:

```lua

function mod.do_stuff()
    mod:echo("Stuff done")
end

mod:keybind("keybind_setting_name", "do_stuff")
```
