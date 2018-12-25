# Hooks


<!--========================================================================-->
## `VMFMod:hook_safe`
Provides a callback after a function is called.

The handler is executed in _protected mode_: any errors are not propagated, but they are logged (see [logging](modules/logging.md)).


**Parameters**

+ `obj` _[table]_ Table holding the method.
+ `method` _[string]_ Name of the method.
+ `handler` _[function]_ Hook handler.
  + `...` _[*]_ The arguments of `obj[]


<!--========================================================================-->
## `VMFMod:hook`

Hook into a function, allowing to replace its behaviour.

Your hook may not be called


!> The handler is **NOT** executed in _protected mode_. Any error inside will crash the game. Consider cheking if [hook_safe](#hook_safe) suits your needs.


Can be `_G` to replace global m.

**Parameters**

+ `obj` _[table]_ Table holding the method.
+ `method` _[string]_ Name of the method.
+ `handler` _[function]_ Hook handler.
  + `func`

### Example

This is a simple example that instantly the elf when she is downed.

```lua
mod:hook(PlayerUnitHealthExtension, "_knock_down", function(func, self, unit)

    -- Hook functions are _always_ called,
    -- even if the mod/mutator is not toggled on.
    -- If it isn't enabled, we just tail-call the original function.
    if not mod:is_enabled() then
        return func(self, unit)
    end

    local unit_owner = Managers.player:owner(unit)
    local hero_name = unit_owner:profile_display_name()

    -- Elves die
    if hero_name == "wood_elf" then
        self:die(unit)
        return
    end
    
    return func(self, unit)

    -- We can modify
    local players = Managers.players:human_players()

    -- Kill the knocked-down player.
    
end)
```


<!--========================================================================-->
## `VMFMod:hook_origin`
!> This hooking function should be sparingly used, since it can cause incompatibilities and crash the game if you're not careful. Consider checking if [hook_safe](#hook_safe) suits your needs.

Allows you to direcrly hook a function, replacing it. The original function will never be called. This hook will not be part of the hook chain proper, instead taking the place of the original function. There is a limit of a single origin hook for any given function.


**Parameters**

+ `obj` _[table]_ Table holding the method.
+ `method` _[string]_ Name of the method.
+ `handler` _[function]_ Hook handler.
  + 


<!--========================================================================-->
## `VMFMod:hook_enable`
**Parameters**
+ `obj` _[table]_
+ `method` 


<!--========================================================================-->
## `VMFMod:hook_disable`

**Parameters**

+ `obj` _[table]_
+ `method` 


<!--========================================================================-->
## `VMFMod:enable_all_hooks`
Enable all hooks of this mod.


<!--========================================================================-->
## `VMFMod:disable_all_hooks`
Disable all the hooks of this mod.
