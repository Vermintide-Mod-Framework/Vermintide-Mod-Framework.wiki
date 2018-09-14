# Logging

VMF provides logging facilities for mods. `print` should be avoided.


Here are the default output channels for each level:

| Level     | Default output    |
| --------- | ----------------- |
| Echo      | Log and chat      |
| Error     | Log and chat      |
| Warning   | Log and chat      |
| Info      | None              |   
| Debug     | None              |


All functions receive a variable number of arguments otionally formatting its variable number of arguments following the same rules as the `printf` family of standard C functions.
See [string.format](https://www.lua.org/manual/5.1/manual.html#pdf-string.format) in the standard Lua libraries for more information on how the formatting works.
Whether the message is written to the log file, chat, none or both is controlled in the VMF options menu.

<!--========================================================================-->
## `VMFMod:echo`
Write a message in the echo output.

A message to the user.

**Parameters**

+ `message` _[string]_ String message.
+ `...` _[any]_ Formatting parameters.

<!--========================================================================-->
## `VMFMod:error`
Write a message in the error output.

Due to a more serious problem, the software has not been able to perform some function.


**Parameters**

+ `message` _[string]_ String message.
+ `...` _[any]_ Formatting parameters.

<!--========================================================================-->
## `VMFMod:warning`
Write a message in the warning output.

An indication that something unexpected happened, or indicative of some problem in the near future (e.g. ‘disk space low’). The software is still working as expected.

**Parameters**

+ `message` _[string]_ String message.
+ `...` _[any]_ Formatting parameters.

<!--========================================================================-->
## `VMFMod:info`
Write a message in the info output.

Confirmation that things are working as expected.


**Parameters**

+ `message` _[string]_ String message.
+ `...` _[any]_ Formatting parameters.

<!--========================================================================-->
## `VMFMod:debug`
Write a message in the debug output.

Detailed information, typically of interest only when diagnosing problems.


**Parameters**

+ `message` _[string]_ String message.
+ `...` _[any]_ Formatting parameters.
