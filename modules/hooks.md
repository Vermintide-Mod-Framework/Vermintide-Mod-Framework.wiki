# Hooks

This module provides utilities for hooking into other functions.
There are three types of hooks. Please read this thoroughtly and make sure you understand it.

+ **Safe hooks** are executed after the hooked function is called but just before it returns. These are executed in a protected context (errors are not propagated) and should never modify any of its arguments. That is, a safe hook 
+ **Regular hooks** form a hook chain, with the original function at the root. Whenever the hooked function is called, the first hook is called. Hooks are not required to call the next one in the chain, so your function may never be executed.
+ ** Origin hooks** are a way of replacing the root function in a hook chain. 

<!--========================================================================-->
## `VMFMod:hook_safe`
Adds a listener to be executed after a function is called.

The handler is executed in _protected mode_: any errors are not propagated, but they are logged as an error (see [logging](modules/logging.md#vmfmoderror)).

The handler is execute _after_ the method has finished executing but just _before_ it returns.

**Parameters**

+ `obj` _[table]_ Table holding the method.
+ `method` _[string]_ Name of the method.
+ `handler` _[function]_ Hook handler.
  + `...` _[any]_ Function arguments.


<!--========================================================================-->
## `VMFMod:hook`
Hook into a function, allowing to replace its behaviour.

This is the core function that allows modders to alter any behaviour of Vermintide in a compatible way.

!> **A hook may not be executed when the function is called.** A hooks are _not_ required to call the next one in the chain. Thus, any hook may cut the chain short by not from calling `func`. Any subsequent hooks in the chain will never be executed. If this is a dealbreaker, consider the alternative [`hook_safe`](#VMFModhook_safe) that is always executed.

!> **Handlers are NOT executed in protected mode.** Any uncaught error inside a hook handler will **crash the game**. Before using `hook`, check if [hook_safe](#hook_safe) can suit your needs.

> **Hook handlers are executed even if the mod is disabled.** If your mod is toggable, it is your responsability to check if the mod is enabled or to manually [`VMFMod:hook_enable]

The first argument, `obj` can be a table or a string. If it is a string, it is interpreted as a path to an object, and its evaluation will be defered until all mods have finished loading.

**Parameters**

+ `obj` _[table|string]_ Table holding the method.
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
Togglable mods may have to check if they are enabled. This simple mod terminates the elf when she is downed.

```lua
mod:hook(PlayerUnitHealthExtension, "_knock_down", function(func, self, unit)
    -- (1) If the mod isn't enabled, we tail-call the function.
    if not mod:is_enabled() then
        return func(self, unit)
    end

    -- (2) Handle a special case: if the elf is being knocked down, then
    --     she is instantly killed. Notice that in this case `func` will
    --     never have been called.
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
Replace a function entirely with a custom handler.


!> **The same caveats of [`VMFMod:hook`](#VMFModhook) also apply here.** Before using `hook_origin`, check if [hook_safe](#hook_safe) can suit your needs.

!> **There can only be one origin hook per function.** Avoid `hook_origin` to improve compatibility with other mods.


Allows you to direcrly hook a function, replacing it. The original function will never be called. This hook will not be part of the hook chain proper, instead taking the place of the original function. There is a limit of a single origin hook for any given function.


**Parameters**

+ `obj` _[table]_ Table holding the method.
+ `method` _[string]_ Name of the method.
+ `handler` _[function]_ Hook handler.
  + `...` _[any]_ Function arguments.


<!--========================================================================-->
## `VMFMod:hook_enable`
Re-enables all hooks belonging to this mod attached to the given function.

**Parameters**

+ `obj` _[table]_ Table holding the method.
+ `method` _[string]_ Name of the method.


<!--========================================================================-->
## `VMFMod:hook_disable`
Reenabless all hooks belonging to this mod attached to the given function.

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
## The `allow_rehooking` setting
+ **Type:** _[boolean]_
+ **Default:** `false`
