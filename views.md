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

<!--========================================================================-->
## Examples

### Custom View Class

```lua
CustomView = class(CustomView)

-- Optional. Executed when instantiating your custom view with `CustomView:new`
function CustomView:init(ingame_ui_context)
  -- Good idea to create an input service here for use within the view
  local input_manager = ingame_ui_context.input_manager
  input_manager:create_input_service("custom_view_name", "IngameMenuKeymaps", "IngameMenuFilters")
  input_manager:map_device_to_service("custom_view_name", "keyboard")
  input_manager:map_device_to_service("custom_view_name", "mouse")
  input_manager:map_device_to_service("custom_view_name", "gamepad")
  self.input_manager = input_manager
end

-- Optional. Executed by `ingame_ui` after transitioning to your custom view.
-- Supplied the transition params that are supplied to the transition function
function CustomView:on_enter(transition_params)
  -- Disable other input services
  local input_manager = self.input_manager
  input_manager:block_device_except_service("custom_view_name", "keyboard", 1)
  input_manager:block_device_except_service("custom_view_name", "mouse", 1)
  input_manager:block_device_except_service("custom_view_name", "gamepad", 1)
end

-- Required. Executed by `ingame_ui` every tick.
function CustomView:update(dt, t)

end

-- Required. Return our custom input service here.
function CustomView:input_service()
  return self.input_manager:get_service("custom_view_name")
end
```

### Custom View Registration

```lua
local view_data = {
  view_name = "custom_view_name",
  view_settings = {
    init_view_function = function(ingame_ui_context)
      return CustomView:new(ingame_ui_context)
    end,
    active = {        -- Only enable in keep
      inn = true,
      ingame = false
    },
    blocked_transitions = {
      inn = {},
      ingame = {}
    }
  },
  view_transitions = {
    open_custom_view = function(ingame_ui)
      ingame_ui.current_view = "custom_view_name"
    end,
    close_custom_view = function(ingame_ui)
      ingame_ui.current_view = nil
    end
  }
}
mod:register_view(view_data)
```

### Opening Your Custom View

#### Lua
```lua
local ignore_active_menu
local should_fade
local transition_params
mod:handle_transition("open_custom_view", ignore_active_menu, should_fade, transition_params)
```

#### Keybind
```lua
-- mod_data.lua

return {
  name = "",
  description = "",
  . . .
  options = {
    widgets = {
      {
        setting_id = "open_custom_view",
        type = "keybind",
        keybind_type = "view_toggle",
        view_name = "custom_view_name",
        keybind_trigger = "pressed",
        default_value = {},
        transition_data = {
          open_view_transition_name = "open_custom_view",
          close_view_transition_name = "close_custom_view",
          transition_fade = true
        }
      }
    }
  }
}
```

