# Custom HUD Components

VMF provides support for injecting custom UI components into Vermintide 2's HUD.

> **Custom HUD Components are exclusive to Vermintide 2.** Vermintide 1 does not use components.

<!--========================================================================-->
## Functions

<!--========================================================================-->
### `VMFMod:register_hud_component`
Register a component with Vermintide 2's HUD.

**Parameters**

+ `component_settings` _[table]_
  + `class_name` _[string]_ (required) Name of the class containing the component logic.
  + `visibility_groups` _[table]_ (required) Array of visibility group names for the component to be included in. "alive" is most common.
  + `use_hud_scale` _[boolean]_ (optional) Set to 'true' if the component should scale with the rest of the HUD.
  + `validation_function` _[function]_ (optional) Function called by IngameHud to determine whether to create the component. Return 'true' from this function to enable the component. Exclude this parameter to always enable the component.
    + `ingame_ui_context` _[table]_ The current ui context.
    + `is_in_inn` _[boolean]_ True if the user is in the keep.

**Returns**

+ `success` _[boolean]_ True if the component was successfully injected.

<!--========================================================================-->
## Examples

### Component Class

```lua
ExampleComponent = class(ExampleComponent)

-- Executed when the component is created; provided IngameHud and the current ui context
function ExampleComponent:init(parent, ingame_ui_context)
  Imgui.open_imgui()
end

-- Executed every frame; provided time since last updated, the current time, and the local player
function ExampleComponent:update(dt, t, player)
  -- Component logic, draw calls, etc.

  Imgui.begin_window("Example Component")
  
  self.input = Keyboard.any_pressed() or self.input

  if self.input then
    Imgui.text(Keyboard.button_name(self.input))
  end

  Imgui.end_window()
end

function ExampleComponent:destroy()
  Imgui.close_imgui()
end
```

### Component Registration

```lua
local mod = get_mod("example_mod")
  
mod:dofile("path/to/component")
mod:register_hud_component({
  class_name = "ExampleComponent",
  use_hud_scale = true,
  visibility_groups = {
    "alive"
  },
  validation_function = function (ingame_ui_context, is_in_inn)  -- Only enable the component if we're in the keep
    return is_in_inn
  end
})
```
