# Settings

VMF has a built-in settings manager, through which you can provide a way for users to configure your mod, and persist those settings between sessions.

+ **Settings are namespaced.** Two mods can define a setting with the same name and they will be independent of each other.
+ **Only [JSON](http://www.json.org) serializable types can be stored.** See the table below for the equivalent types between Lua and JSON.
+ **Data is stored in the game's configuration file.** Stored settings will persist between sessions and mod re-installs. The file locations are:
    + VT1: `%AppData%\Fatshark\Warhammer End Times Vermintide\user_settings.config`
    + VT2: `%AppData%\Fatshark\Vermintide 2\user_settings.config`
+ **Settings are not immediately flushed.** The following events
  + The game state changes.
  + Mods are reloaded.
  + The mod options menu is closed.


### Type correspondence

| JSON type | Lua type                          |
| -         | -                                 |
| null      | nil                               |
| number    | number                            |
| string    | string                            |
| boolean   | boolean                           |
| array     | array-like table                  |
| object    | map-like table<super>*</super>    |

> **TIP:** To ensure a table is stored as a map, convert all keys to strings ([`tostring`](https://www.lua.org/manual/5.1/manual.html#pdf-tostring)).
>
> JSON object keys can _only_ be strings (http://www.json.org).

Note that mixed tables *cannot* be serialized.

If the game will crash before reaching any of these events, changed settings won't be saved.

There are 2 ways of interacting with mod settings:
} Directly
} Via Mod Options menu


<!--========================================================================-->
## Functions

!> **Storing and retrieving tables is slow.** Tables are cloned every time they are accessed.
So try to save them only when your mod is about to be unloaded, and retrieve them when mod is loaded.

<!--========================================================================-->
### `VMFMod:set`
Assigns a value to a setting.

**Parameters**

+ `setting_id` _[string]_ Setting identifier.
+ `setting_value` _[any]_ Saved data.
+ `notify_mod` _[boolean?]_ If `true`, the [`mod.on_setting_changed`](modules/events.md#on_setting_changed) event will be triggered.


<!--========================================================================-->
### `VMFMod:get`
Retrieves the value of a setting.

**Parameters**

- `setting_id` _[string]_ - Setting identifier.

**Returns**

The value of the setting, or `nil` if it is not set.

> **Don't use these calls if you don't really need to.** `mod:get` and `mod:set` calls are pretty fast, but accessing local variables is much faster. The [`mod.on_setting_changed`](modules/events.md#on_setting_changed) callback can be used to listen for setting changes.
