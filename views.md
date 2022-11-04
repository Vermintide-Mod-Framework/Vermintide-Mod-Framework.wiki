# Custom views

VMF provides support for injecting custom views into Vermintide's UI system.

> **View names and transitions are NOT namespaced.** Be careful of name clashes with other mods.


<!--========================================================================-->
## Functions

<!--========================================================================-->
### `VMFMod:handle_transition`
Wraps ingame_ui transition handling calls with safety checks.

**Parameters**

+ `transition_name` _[string]_ Name of the transition to be performed.
+ `ignore_active_menu ` _[boolean]_ If 'ingame_ui.menu_active' should be ignored.
+ `fade ` _[boolean]_ If transition should be performed with fade.
+ `transition_params` _[?]_ Parameter which will be passed to callable transition function, 'on_exit' method of the old view and 'on_enter' method of the new view.

**Returns**

+ `success` _[boolean]_ Indicator of whether the function execution was successful.

<!--========================================================================-->
### `VMFMod:register_view`
Register a view with Vermintide's UI system.

**Parameters**

+ `view_data ` _[table]_ View definition.
  + `view_name` _[string]_ Name of the custom view
  + `view_transitions` _[table]_ Collection of custom transition functions (used with Keybind widgets and/or `VMFMod:handle_transition` above)
    + Supplied current `ingame_ui`. 
    + Set `ingame_ui.current_view` to `view_name` to transition to your custom view; set to `nil` to close any open views
  + `view_settings` _[table]_
    + `init_view_function` _[function]_ Initialize and return the instance of your custom view here
    + `active` _[table]_ Whether or not the custom view can be opened, either in the keep or in a game
      + `inn` _[boolean]_
      + `ingame` _[boolean]_
    + `blocked_transitions` _[table]_
      + `inn` _[table]_ Array of transition names that are disallowed in the keep
      + `ingame` _[table]_ Array of transition names that are disallowed in an active game

**Returns**

+ `success` _[boolean]_ Indicator of whether the function execution was successful.
