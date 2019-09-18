# Custom views

VMF provides support for injecting custom views into Vermintide's UI system.

> **View names are NOT namespaced.** Be careful of name clashes with other mods.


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
  + `view_name` _[string]_
  + `view_transitions` _[table]_
  + `view_settings` _[table]_

**Returns**

+ `success` _[boolean]_ Indicator of whether the function execution was successful.
