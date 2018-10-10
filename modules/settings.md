# Settings

VMF has a built-in settings manager, through which you can provide a way for users to configure your mod, and persist those settings between sessions.

+ **Settings are namespaced.** Two mods can define a setting with the same name.
+ **Only [JSON](http://www.json.org) serializable types can be stored.** See the table below for the equivalent types between Lua and JSON.
+ **Settings are persistent between sessions.** Data is saved in the game's configuration file, and is persistent between sessions and mod re-installs. The file locations are:
    + VT1: `%AppData%\Fatshark\Warhammer End Times Vermintide\user_settings.config`
    + VT2: `%AppData%\Fatshark\Vermintide 2\user_settings.config`
+ **Settings are not immediately flushed.** The following events
  + The game state changes.
  + Mods are reloaded.
  + The mod options menu is closed.


### Type correspondence between Lua and JSON

| JSON type | Lua type                          |
| -         | -                                 |
| `null`    | `nil`                             |
| number    | number                            |
| string    | string                            |
| boolean   | boolean                           |
| array     | array-like table                  |
| object    | map-like table<super>*</super>    |

> **TIP:** To ensure a table is stored as a map, convert all keys to strings ([`tostring`](https://www.lua.org/manual/5.1/manual.html#pdf-tostring)).
> JSON object keys can _only_ be strings.

Note that mixed tables *cannot* be serialized.

If the game will crash before reaching any of these events, changed settings won't be saved.

There are 2 ways of interacting with the mod's settings:
- Directly
- Via Mod Options menu


<!--========================================================================-->
## `VMFMod:set`
Assigns a value to a setting.

**Parameters**

+ `setting_id` _[string]_ Setting's identifier.
+ `setting_value` _[any]_ Saved data.
+ `notify_mod` _[boolean?]_ If `true`, the event [`mod.on_setting_changed`](modules/events.md#on_setting_changed) will be triggered.


<!--========================================================================-->
## `VMFMod:get`
Retrieves the value of a setting.

**Parameters**

- `setting_id` _[string]_ - Setting identifier.

**Returns**

The value of the setting, or `nil` if it is not set.


!> **Storing and retrieving tables is slow** because they are cloned every time you save/access them.
So try to save them only when your mod is about to be unloaded, and retrieve them when mod is loaded.

> **Don't use these calls if you don't really need to.** `mod:get` and `mod:set` calls are pretty fast, but accessing local variables is much faster.

You can also specify callback

```lua
mod.on_setting_changed(setting_id)
```

which will be called when mod's setting is changed via:
- Mod Options.
- `mod:set` call with `notify_mod` argument set to `true`.