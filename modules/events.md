# Events

VMF provides a callback system to notify mods of important events. To listen for an specific event, just define that method in a `VMFmod` instance.
For example:

```lua
local mod = get_mod("my_mod")

mod.on_game_state_changed = function(status, state_name)
    if status == "enter" and state_name == "StateInGame" then
        mod:chat_broadcast("Attention everyone, we are now entering the Rat Zone.")
    end
end
```

For each callback, the parameters it receives are described.


<!--========================================================================-->
## `on_unload`
Callback executed whenever the game unloads mods.

This happens in two cases:
- Mods are being reloaded (Ctrl+Shift+R)
- The game exits.

**Parameters**

+ `exit_game` _[boolean]_ True if the game is exiting.


<!--========================================================================-->
## `on_update`
Callback executed every game tick.

**Parameters**

+ `dt` _[number]_ Time elapsed since last update, in seconds.


<!--========================================================================-->
## `on_game_state_changed`
Callback executed when the game state changes.

**Parameters**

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
## `on_enabled`
Callback executed when the mod is enabled. This callback is only executed for is_togglable mods (see `is_togglable`).

<!-- #TODO: Is this true? -->
> `initial_call` will be true when mods are reloaded.

**Parameters**

+ `initial_call` _[boolean]_ True if this is the first call after initialization.


<!--========================================================================-->
## `on_disabled`
Callback executed whenever the mod is disabled. This callback is only executed for is_togglable mods (see `is_togglable`).

<!-- #TODO: Is this true? -->
> `initial_call` will be true when mods are reloaded.

**Parameters**

+ `initial_call` _[boolean]_ True if this is the first call after initialization.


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

