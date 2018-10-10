# Hooks

This module provides utilities for modifying the behaviour of other functions.

Regular hooks are an extensible way of modifying the behaviour of existing functions.

In essence, it allows mods to [monkey patch](https://en.wikipedia.org/wiki/Monkey_patch) any function.

Its purpose is to allow multiple mods to hook into the same function in a compatible way.


!> **When a toggable mod is disabled, all of its hooks are disabled.** If this isn't desirable, you can re-enable them inside [`on_disabled`](modules/events.md#on_disabled).


<!--========================================================================-->
## Hook type comparison
There are three types of hooks. Here's a quick overview of the differences between each. Read this carefully to choose the most suitable hook type.

### Safe
+ **Executed when** the hooked function has fully executed but just before it returns.
+ **Protected context?** Yes (errors are _not_ propagated).
+ **Use when** you want to be notified of an event.
+ **Caveats:** Safe hooks should _never_ modify their arguments (eg, never do `arg.key = val`).

### Regular
+ **Executed when** the hooked function is called. The first hook is called which may in turn call the next one in the chain. The original function is always at the root (last one).
+ **Protected context?** No. Errors will crash the game.
+ **Use when** you want to modify the behaviour of a function.
+ **Caveats:**: Hooks are _not_ required to call the next one in the chain, so your function may never be executed.

### Origin
+ **Executed when** the hook chain reaches the end.
+ **Protected context?** No. Errors will crash the game.
+ **Use when** you want to _replace_ the original function.  The original function will never be executed.
+ **Caveats:** There can only be one origin hook per function, across all mods.


<!--========================================================================-->
## `VMFMod:hook_safe`
Adds a listener to be executed whenever a function is called.

The handler is executed in _protected mode_: any errors are not propagated, but they are logged as an error (see [Logging](modules/logging.md#vmfmoderror)).
Furthermore, the handler is executed _after_ the method has finished executing but just _before_ it returns.

The first argument, `obj` can be a table or a string. If it is a string, it is interpreted as a path to an object, and its evaluation will be defered until all mods have finished loading.

**Parameters**

+ `obj` _[string|table]_ Table holding the method. When this argument is a string, the hooking is defered.
+ `method` _[string]_ Name of the method.
+ `handler` _[function]_ Hook handler.
  + `...` _[any]_ Function arguments.


<!--========================================================================-->
## `VMFMod:hook`
Hook into a function, allowing to replace its behaviour.

This is the core function that allows modders to alter any behaviour of Vermintide in a compatible way.

!> **A hook may not be executed when the function is called.** Hook handlers are _not_ required to call the next one in the chain. Thus, any hook may cut the chain short by not calling `func`. Any subsequent hooks in the chain will never be executed. If this is a dealbreaker, consider the alternative [`hook_safe`](#VMFModhook_safe) that is always executed.

!> **Handlers are NOT executed in protected mode.** Any uncaught error inside a hook handler will **crash the game**. Before using `hook`, check if [hook_safe](#VMFModhook_safe) can suit your needs.


The first argument, `obj` can be a table or a string. If it is a string, it is interpreted as a path to an object, and its evaluation will be defered until all mods have finished loading.

**Parameters**

+ `obj` _[string|table]_ Table holding the method. When this argument is a string, the hooking is deferred.
+ `method` _[string]_ Name of the method.
+ `handler` _[function]_ Hook handler.
  + `func` _[function]_ Next function.
  + `...` _[any]_ Function arguments.

#### Example 1
Hooking into a function allows modifying both the input and the output. Here's a simple example illustrating a common pattern:

```lua
mod:hook(math, "cos", function(func, angle)
    -- (1) Arguments to the function are modified.
    angle = angle - math.pi
    local val = func(angle)

    -- (2) Return values are modified.
    val = -val
    return val
end)
```

#### Example 2
This simple mod kills the elf when she is downed.

```lua
mod:hook(PlayerUnitHealthExtension, "_knock_down", function(func, self, unit)
    -- If the elf is being knocked down, then she is instantly killed.
    -- Notice that in this case `func` will never have been called.
    local unit_owner = Managers.player:owner(unit)
    local hero_name = unit_owner:profile_display_name()

    if hero_name == "wood_elf" then
        self:die(unit)
        return
    end
    
    return func(self, unit)
end)
```


<!--========================================================================-->
## `VMFMod:hook_origin`
Replace a function with a custom handler.

!> **The same caveats of [`VMFMod:hook`](#VMFModhook) also apply here.** Before using `hook_origin`, check if [hook_safe](#hook_safe) can suit your needs.

!> **There can only be one origin hook per function.** Avoid `hook_origin` to improve compatibility with other mods.

Allows you to direcrly hook a function, replacing it. The original function will never be called. This hook will not be part of the hook chain proper, instead taking the place of the original function. There is a limit of a single origin hook for any given function.

The first argument, `obj` can be a table or a string. If it is a string, it is interpreted as a path to an object, and its evaluation will be defered until all mods have finished loading.

**Parameters**

+ `obj` _[string|table]_ Table holding the method. When this argument is a string, the hooking is defered.
+ `method` _[string]_ Name of the method.
+ `handler` _[function]_ Hook handler.
  + `...` _[any]_ Function arguments.


<!--========================================================================-->
## `VMFMod:hook_enable`
Re-enables all hooks belonging to this mod that are attached to the given function.

**Parameters**

+ `obj` _[table]_ Table holding the method.
+ `method` _[string]_ Name of the method.


<!--========================================================================-->
## `VMFMod:hook_disable`
Disables all hooks belonging to this mod that are attached to the given function.

**Parameters**

+ `obj` _[table]_ Table holding the method.
+ `method` _[string]_ Name of the method.


<!--========================================================================-->
## `VMFMod:enable_all_hooks`
Enable all hooks belonging to this mod.


<!--========================================================================-->
## `VMFMod:disable_all_hooks`
Disable all the belonging to this mod.


<!--========================================================================-->
## The `allow_rehooking` setting (legacy)
+ Type: `boolean`
+ Default: `false`

When this setting is set to `true`, the mod is allowed to replace a hook by hooking into it again.

This setting was added for compatibility to emulate old VMF behaviour. New mods shouldn't use it.
