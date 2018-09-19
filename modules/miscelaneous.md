# Miscelaneous


<!--========================================================================-->
## `VMFMod:pcall`
Safely execute a function.

**Parameters**

+ `func` _[function]_
+ `...` _[any]_

**Returns**


<!--========================================================================-->
## `VMFMod:dofile`
Safely executes a file.

**Parameters**

+ `file_path` _[string]_

**Returns**


<!--========================================================================-->
## `vmf.xpcall`

**Parameters**

+ `mod` _[VMFMod]_
+ `error_prefix` _[string]_
+ `func` _[function]_
+ `...` _[any]_

**Returns**


<!--========================================================================-->
## `vmf.xpcall_no_return_values`

**Parameters**

+ `mod` _[VMFMod]_ Mod instance.
+ `error_prefix` _[string]_ Error message prefix.
+ `func` _[function]_ Function.
+ `...` _[any]_ Arguments.


<!--========================================================================-->
## `vmf.xpcall_dofile`

**Parameters**

+ `mod` _[VMFMod]_
+ `error_prefix` _[string]_
+ `file_path` _[string]_

**Returns**


<!--========================================================================-->
## `VMFMod:persistent_table`

**Parameters**

+ `table_name` _[string]_
+ `default_table` _[table]_

**Returns**

<!--========================================================================-->
## `vmf.check_wrong_argument_type`

**Parameters**

+ `mod` _[VMFMod]_ Mod instance.
+ `vmf_function_name` _[string]_ Name of the function.
+ `argument_name` _[string]_ Name of the argument.
+ `argument` _[any]_ Value being checked.
+ `...` _[string]_ Valid types.

**Returns**

If the argument is of the wrong type, `true` is returned.


<!--========================================================================-->
## `vmf.throw_error`
Throw an error.

**Parameters**

+ `error_message` _[string]_
+ `...` _[any]_


<!--========================================================================-->
## `VMFMod:dump`

**Arguments**

+ `dumped_object` _[table]_
+ `dumped_object_name` _[string?]_
+ `max_depth` _[number]_

<!--========================================================================-->
## `VMFMod:dump_to_file`
+ **Alias:** `VMFMod:dtf`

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

Returned table values shouldn't be modified, because it can lead to unexpected VMF behaviour.

Possible entry names:
| Key               | Description                           |
| -                 | -                                     |
| `name`            | System mod name                       |
| `readable_name`   | Readable mod name                     |
| `description`     | Mod description                       |
| `is_togglable`    | If the mod can be disabled/enabled    |
| `is_enabled`      | If the mod is curently enabled        |
| `is_mutator`      | If the mod is mutator                 |
| `mutator_config`  | Mutator config                        |

**Parameters**

+ `key` _[string]_ Data entry name.

**Returns**

Associated value.


<!--========================================================================-->
# `VMFMod.keybind`

**Parameters**

+ `setting_name` _[string]_
+ `action_name` _[string]_
+ `keys` _[?]_
