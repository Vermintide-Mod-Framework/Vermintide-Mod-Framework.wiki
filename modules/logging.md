# Logging

Vermintide Mod Framework provides logging facilities for mods.


The following table has the default action for each level:

| Level     | Default output    |
| --------- | ----------------- |
| Echo      | Log and chat      |
| Error     | Log and chat      |
| Warning   | Log and chat      |
| Info      | None              |   
| Debug     | None              |




Writes a message to the echo stream, optionally formatting its variable number of arguments following the same rules as the `printf` family of standard C functions.
See [string.format](https://www.lua.org/manual/5.1/manual.html#pdf-string.format) in the standard Lua libraries for more information on how the formatting works.
Whether the message is written to the log file, chat, none or both is controlled in the VMF options menu.

<!--========================================================================-->
## `VMFMod:mod:debug`
**Parameters**
+ `message` _[string]_ 
+ `...` _[*]_ Blah

<!--========================================================================-->
## `VMFMod:mod:error`
**Parameters**
+ `message` _[string]_ 
+ `...` _[*]_ Blah

<!--========================================================================-->
## `VMFMod:mod:warning`
**Parameters**
+ `message` _[string]_ 
+ `...` _[*]_ Blah

<!--========================================================================-->
## `VMFMod:mod:info`
**Parameters**
+ `message` _[string]_ 
+ `...` _[*]_ Blah

<!--========================================================================-->
## `VMFMod:mod:debug`
**Parameters**
+ `message` _[string]_ 
+ `...` _[*]_ Blah
