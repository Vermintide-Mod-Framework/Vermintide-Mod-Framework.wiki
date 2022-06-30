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
  + `validation_function` _[function]_ (optional) Function called by ingame_hud to determine whether to create the component.
                                                  Return 'true' from this function to enable the component.
                                                  Exclude this parameter to always enable the component.

**Returns**

+ `success` _[boolean]_ True if the component was successfully injected