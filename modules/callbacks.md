# Callbacks

VMF provides a callback system to notify mods of some common events. Whenever certain events occur, 

```lua

local mod = get_mod("my_mod")

function mod.on_game_state_changed(status, state_name)
    if status == "enter" and state_name == "StateInGame" then
        mod:
    end

end



```


<!--========================================================================-->
## `on_enabled`
Callback executed when the mod is enabled.


<!--========================================================================-->
## `on_disabled`
Callback executed whenever the mod is disabled.

<!--========================================================================-->
## `on_update`
Callback executed every game tick.

**Parameters**

+ `dt` _[number]_ Time elapsed since last update, in seconds.

<!--========================================================================-->
## `on_unload`
Callback executed whenever the game unloads mods.

This happens in two cases: when mods are reloaded, and when exiting the game.

**Parameters**

+ `exit_game` _[boolean]_ True if the game is exiting.


<!--========================================================================-->
## `on_game_state_changed`
Callback executed when the game state changes.

**Arguments received**

+ `status` _[string]_ Either `"enter"` or `"exit"`
+ `state_name` _[string]_ New state being entered. Usually one of the following:
  + `"StateSplashScreen"`: Initial loading and splash screens.
  + `"StateLoading"`: Loading screen.
  + `"StateInGame"`: In game.
  + `"StateDemoEnd"`: Special state after a `GameModeDemo` ends. 


<!--========================================================================-->
## `on_setting_changed`
Callback executed when a mod setting is changed.

This callback is executed whenever `mod:set` is called with it's third argument set to `true`. Eg,

```lua
mod:set("foo", 42, true) --> Will trigger mod.on_setting_changed
```

This can happen if the setting has an associated [widget](guides/configuration.md)


<!--========================================================================-->
## `on_user_joined`
Callback executed when a player with the same mod joins the game. 

!> **ATTENTION:** This event will _only_ be called for mods which have registered a network call. See [networking](modules/networking.md).

**Parameters**


<!--========================================================================-->
## `on_user_left`
Callback executed when a player with the same mod leaves the game.

!> **ATTENTION:** This event will _only_ be called for mods which have registered a network call. See [networking](modules/networking.md).


<!--========================================================================-->
## `on_all_mods_loaded`
Callback executed when VMF finishes loading all mods.

