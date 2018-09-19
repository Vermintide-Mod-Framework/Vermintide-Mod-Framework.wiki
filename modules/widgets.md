# Widgets

You can create options for your mod, so mod's users will be able to change mod's settings themselves.

Options can be defined in `mod_data.options`. It has 2 fields:
+ `widgets` - options widgets definition
+ `collapsed_widgets` - list of `setting_id`s of widgets that should be collapsed by default (used only when mod is initialized for the first time)

All widgets (except for `group`) have both `setting_id` and `default_value` field.

When mod's widgets are successfully initialized, VMF will iterate through all widgets, and if setting of some widget was not set before, it will be set to `default_value`. It all happens during `mod_data` initialization, so when your mod's script will be executed, all setting in widgets will be already initialized.

Since Mod Options in built upon settings manager calls, you can get your settings via `mod:get`. You can also do `mod:set`, but it must contain acceptable value for widget, otherwise it can lead to unexpected consequences.


## Widgets definition

Generic widget data specific for all widgets (with few exceptions).

```lua
{
  setting_id    = "setting_id",
  type          = "group/checkbox/dropdown/keybind/numeric",
  title         = "title_localization_id",
  tooltip       = "tooltip_localization_id",
  default_value = --[[value]],  -- all widgets, except 'group'
  sub_widgets   = { --[[...]] } -- 'group', 'checkbox', 'dropdown' widgets
}
```

+ `setting_id` _[string]_ - Setting's identifier which will be used to save the value currently picked in this widget as the regular setting. This string will be also used as localization_id for widget's title, if `title` is not specified, and `setting_id .. "_description"` as tooltip's localization_id, if `tooltip` is not specified.

+ `type` _[string]_ Widget's type.
+ `title` _[string?]_ Is used as localization_id for widget's title.
+ `tooltip` _[string?]_ Is used as localization_id for widget's tooltip.
+ `default_value` _[any]_ If setting with `setting_id` wasn't set before, it will be set to this value. (Exception: 'group' widget does not require `default_value`)
+ `sub_widgets` _[table]_ Child widgets of current widget. They can be hidden by either collapsing parent widget or by meeting some condition in parent widget.

It is advised to not specify `title` and `tooltip`, as it will add more visual clutter without any benefits, since `settig_id` is already used to localize title and tooltip. So in the next examples they will be skipped.


<!--========================================================================-->
### Group

This widget doesn't do anything by itself. It just groups other widgets.

```lua
{
  setting_id  = "setting_id",
  type        = "group",
  sub_widgets = { --[[...]] }
}
```

This is the only widget that doesn't do anything with its setting. It's needed only for widget identifying.

Child widgets can be hidden only by widget collapsing.

### Checkbox

Simple togglable widget with only 2 states.

```lua
{
  setting_id    = "setting_id",
  type          = "checkbox",
  default_value = true,
  sub_widgets   = { --[[...]] } -- optional
}
```

Widget's setting must have `boolean` type.

Child widgets will be hidden when widget's setting is set to `false`.


<!--========================================================================-->
### Dropdown

Widget that allows to have 2 and more options to be picked from.

```lua
{
  setting_id    = "setting_id",
  type          = "dropdown",
  default_value = --[[value]],
  options = {
    {text = "option_one_localization_id",   value = --[[value]], show_widgets = { --[[...]] }},
    {text = "option_two_localization_id",   value = --[[value]], show_widgets = { --[[...]] }},
    {text = "option_three_localization_id", value = --[[value]], show_widgets = { --[[...]] }},
    {text = "option_four_localization_id",  value = --[[value]], show_widgets = { --[[...]] }},
    {text = "option_five_localization_id",  value = --[[value]], show_widgets = { --[[...]] }}
  },
  sub_widgets = { --[[...]] } -- optional
}
```

Widget's setting must have `string`, `number` or `boolean` type.

+ `options` _[table]_ - Defines list of options that user will be able to pick from.

  - `text` _[string]_ - Option's localization_id.

  - `value` - Widget's setting will be set to this value, when this option is picked.

  - `show_widgets` _[table?]_ - Table with indices of sub_widgets that will become visible, when this option is picked. If not specified, all sub_widgets will be hidden.


<!--========================================================================-->
### Keybind

!> **IMPORTANT:** this description is made for keybind system that is not ready yet. I'll start working on it, once widget definition system is ready. For now, it will work only for `keybind_global = false, keybind_trigger = "pressed", keybind_type = "action_call"`

Widget that allows user to define custom keybinds of any type. Note, there are no checks for duplicating keybinds.

```lua
{
  setting_id      = "setting_id",
  type            = "keybind",
  default_value   = { --[[...]] },
  keybind_global  = true,       -- optional
  keybind_trigger = "pressed/released/held",
  keybind_type    = "action_call/view_toggle/mod_toggle",
  action_name     = "whatever", -- required, if (keybind_type == "action_call")
  view_name       = "whatever"  -- required, if (keybind_type == "view_toggle")
}
```

Widget's setting must be a `table` with 0-4 elements. 0 elements means the keybind is not specified. Specified keybind has to have at least `[1]` element. Elements `[2]`, `[3]` and `[4]` are optional. All 4 elements should have `string` type.

<details>
  <summary>
    Allowed values for table's elements
  </summary>

  `[1]` element:

  | Key Name | Value |
  | --- | --- |
  | Backspace | `backspace` |
  | Tab | `tab` |
  | Enter | `enter` |
  | Caps Lock | `caps lock` |
  | Space | `space` |
  | Page Up | `page up` |
  | Page Down | `page down` |
  | End | `end` |
  | Home | `home` |
  | Left | `left` |
  | Up | `up` |
  | Right | `right` |
  | Down | `down` |
  | Insert | `insert` |
  | Delete | `delete` |
  | 0 | `0` |
  | 1 | `1` |
  | 2 | `2` |
  | 3 | `3` |
  | 4 | `4` |
  | 5 | `5` |
  | 6 | `6` |
  | 7 | `7` |
  | 8 | `8` |
  | 9 | `9` |
  | A | `a` |
  | B | `b` |
  | C | `c` |
  | D | `d` |
  | E | `e` |
  | F | `f` |
  | G | `g` |
  | H | `h` |
  | I | `i` |
  | J | `j` |
  | K | `k` |
  | L | `l` |
  | M | `m` |
  | N | `n` |
  | O | `o` |
  | P | `p` |
  | Q | `q` |
  | R | `r` |
  | S | `s` |
  | T | `t` |
  | U | `u` |
  | V | `v` |
  | W | `w` |
  | X | `x` |
  | Y | `y` |
  | Z | `z` |
  | Win | `win` |
  | Right Win | `right win` |
  | Numpad 0 | `numpad 0` |
  | Numpad 1 | `numpad 1` |
  | Numpad 2 | `numpad 2` |
  | Numpad 3 | `numpad 3` |
  | Numpad 4 | `numpad 4` |
  | Numpad 5 | `numpad 5` |
  | Numpad 6 | `numpad 6` |
  | Numpad 7 | `numpad 7` |
  | Numpad 8 | `numpad 8` |
  | Numpad 9 | `numpad 9` |
  | Numpad * | `numpad *` |
  | Numpad + | `numpad +` |
  | Numpad - | `numpad -` |
  | Numpad . | `numpad .` |
  | Numpad / | `numpad /` |
  | Numpad Enter | `numpad enter` |
  | F1 | `f1` |
  | F2 | `f2` |
  | F3 | `f3` |
  | F4 | `f4` |
  | F5 | `f5` |
  | F6 | `f6` |
  | F7 | `f7` |
  | F8 | `f8` |
  | F9 | `f9` |
  | F10 | `f10` |
  | F11 | `f11` |
  | F12 | `f12` |
  | Num Lock | `num lock` |
  | Scroll Lock | `scroll lock` |
  | Browser Back | `browser back` |
  | Browser Forward | `browser forward` |
  | Browser Refresh | `browser refresh` |
  | Browser Stop | `browser stop` |
  | Browser Search | `browser search` |
  | Browser Favorites | `browser favorites` |
  | Browser Home | `browser home` |
  | Volume Mute | `volume mute` |
  | Volume Down | `volume down` |
  | Volume Up | `volume up` |
  | Next Track | `next track` |
  | Previous Track | `previous track` |
  | Stop | `stop` |
  | Play/Pause | `play pause` |
  | Mail | `mail` |
  | Media | `media` |
  | Start Application 1 | `start app 1` |
  | Start Application 2 | `start app 2` |
  | ; | `;` |
  | = | `=` |
  | , | `,` |
  | - | `-` |
  | . | `.` |
  | / | `/` |
  | \` | `` ` `` |
  | [ | `[` |
  | \\ | `\\` |
  | ] | `]` |
  | ' | `'` |
  | Mouse Left | `mouse left` |
  | Mouse Right | `mouse right` |
  | Mouse Middle | `mouse middle` |
  | Mouse Extra 1 | `mouse extra 1` |
  | Mouse Extra 2 | `mouse extra 2` |
  | Mouse Wheel Up | `mouse wheel up` |
  | Mouse Wheel Down | `mouse wheel down` |
  | Mouse Wheel Left | `mouse wheel left` |
  | Mouse Wheel Right | `mouse wheel right` |

  `[2]`, `[3]` and `[4]` elements:

  | Key Name | Value |
  | --- | --- |
  | Ctrl | `ctrl` |
  | Alt | `alt` |
  | Shift | `shift` |
</details>

+ `keybind_global` _[boolean?]_ - If `true`, keybind will be triggered even when pressed in some menu / loading screen etc.

+ `keybind_trigger` _[string]_ - when specified keybind's action is triggered.

  | Value | Trigger |
  | --- | --- |
  | `pressed` | Keybind is pressed |
  | `released` | Keybind is released |
  | `held` | 2 times: when keybind is pressed and when it's released |

+ `keybind_type` _[string]_ - specifies keybind's action.

  | Value | Behavior |
  | --- | --- |
  | `action_call` | Calls function, specified as mod.`action_name`. If `keybind_trigger` is `held`, calls it 2 times and passes `true` as the first parameter on the first call. |
  | `view_toggle` | Opens / closes custom view with `view_name` name. |
  | `mod_toggle` | Toggles mod's state (enables / disables it). |

+ `action_name` _[string]_ - *(if keybind_type == "action_call")* Mod's function name to be called.

+ `view_name` _[string]_ - *(if keybind_type == "view_toggle")* Custom view's name to be toggled.


<!--========================================================================-->
### Numeric

Widget that allows user to set number value within certain range via widget's slider or manually.

```lua
{
  setting_id      = "setting_id",
  type            = "numeric",
  default_value   = 0,
  range           = {-100, 100},
  unit_text       = "unit_text_localization_id", -- optional
  decimals_number = 2                            -- optional
}
```

Widget's setting must have `number` type.

+ `range` _[table]_ Defines minimum and maximum number's value. Must contain 2 elements of `number` type, such that `range[1] < range[2]`
+ `unit_text` _[string?]_ The `localization_id` of text which will be appended to the numeric value. It will be visible only in mod options and will not be appended to actual setting's value.
+ `decimals_number` _[any]_ Allowed number of decimal digits for widget's setting's value.

<!--
# Tips

+ don't bind keybinds if not needed
+ checkbox + dropdown instead of complicated dropdown
+ if you have text that doesn't need to be translated, just leave "en"
+ don't forget to check values of parent widgets

-->

<!--========================================================================-->
## `VMFMod.register_new_view`

**Parameters**

+ `new_view_data` _[table]_
  + `view_settings` _[table]_
    + `active` _[table]_
      + `ingame` _[boolean]_
      + `inn` _[boolean]_
    + `blocked_transitions` _[table]_
      + `ingame` _[table]_
      + `inn` _[table]_
  + `hotkey_action_name` _[string]_
  + `hotkey_name` _[string]_
  + `hotkey_transition_name` _[string]_
  + `init_view_function` _[function]_
  + `mod_name` _[string]_

