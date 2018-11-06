# Debugging

VMF provides some methods to assist with the debugging of mods.

<!--========================================================================-->
## Functions

<!--========================================================================-->
### `VMFMod:persistent_table`
Create a table that will persist between mod reloads.

The first time this function is called in a session, it will create a table or return the one received as default.
Subsequent calls within the same session will return the same table, even after a mod reload.
The information in the table is **not** stored when the game is closed.
Persistent tables are namespaced. Two different mods can have a table with the same name.

!> **The default value is NOT copied.**

**Parameters**

+ `table_name` _[string]_ Table identifier.
+ `default_table` _[table]_ Default table.

**Returns**

The persistent table, default table or a new empty table.


<!--========================================================================-->
### `VMFMod:dump`
Dumps a table to the game log. It can be effectively used with developer console to examine some table's contents in real time.

**Arguments**

+ `dumped_object` _[table]_ Table to inspect.
+ `dumped_object_name` _[string?]_ Optional string with the table name.
+ `max_depth` _[number]_ How many levels of nested tables will be dumped.

!> **This method dumps tables recursively and doesn't check for already scanned tables.**

<!--========================================================================-->
### `VMFMod:dump_to_file`
+ **Alias:** `VMFMod:dtf`

Dumps a table to a JSON file.

!> **This method is currently broken in Vermintide 2, because writing to files was stripped.**

**Arguments**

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
+ `keys` _[table]_ Keybind table. See the [Keybind widget](modules/widgets.md#keybind).

For example:

```lua

function mod.do_stuff()
    mod:echo("Stuff done")
end

mod:keybind("keybind_setting_name", "do_stuff")
```
