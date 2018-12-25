# Safe calls

Execute functions and files in a protected context.

> **Some errors are fatal even when inside a protected context.** 


<!--========================================================================-->
## Functions


<!--========================================================================-->
### `VMFMod:pcall`
Execute a function in a protected context.

A common idiom is to pass an anonymous function:

```lua
mod:pcall(function()
    -- Do risky things in here
    local a = 1 + nil
end)
```

**Parameters**

+ `func` _[function]_ Function.
+ `...` _[any]_ Arguments to the function.

**Returns**

+ `...` _[any]_ Return values of the function.


<!--========================================================================-->
### `VMFMod:dofile`
Safely executes a file.

This is similar to calling `loadfile` and then `pcall` on the loaded chunk.

**Parameters**

+ `file_path` _[string]_ Path to the file, without the `.lua` extension.

**Returns**

+ `...` _[any]_ Values returned by the file.

