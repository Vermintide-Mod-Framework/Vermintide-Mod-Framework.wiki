# Vermintide 1 code walkthrough

## Game directory structure

+ [`backend/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/backend)
  Contains code for a local backend for tests, some item data and the loot tables.
+ [`core/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/core)
  Looks like related to extensions
+ [`dialogues/generated/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/dialogues/generated/)
  Dialogue definitions. As the path indicates, they're likely automatically generated from another source.
+ [`foundation/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/foundation)
  + [`boot/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/foundation/boot)
    Main entrypoint and core callback definitions, i.e. `init`, `update`, `render` & `shutdown`.
  + [`managers/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/foundation/managers)
    Core managers which are independent of the game.
  + [`util/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/foundation/util)
    Collection of utilities.
+ [`levels/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/levels)
  Contains the positions of some interest points and nav data for the maps.
+ [`scripts/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/scripts)
  Main game code.
  + [`entity_system/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/scripts/entity_system)
    The [entity component system](#entity-component-system) used for game entities.
  + [`flow/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/scripts/flow)
    Lua functions callable from [Flow](#flow).
  + [`game_state/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/scripts/game_state)
    Different game states the game can be in.
  + [`helpers/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/scripts/helpers)
    A library of helper functions for computing.
  + [`managers/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/scripts/managers)
  + [`network/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/scripts/network)
    Networking.
  + [`network_lookup/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/scripts/network_lookup)
    Definitions of network constants.
  + [`settings/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/scripts/settings)
    Core game defintions. Mostly plain old Lua objects, likely intended to be edited by game designers.
  + [`ui/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/scripts/ui)
  + [`unit_extensions/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/scripts/unit_extensions)
  + [`utils/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/scripts/utils)
+ [`tools/asset_test/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/tools/asset_test)
  Leftover debug code. Unused.

## Managers
Managers are global singletons that hold pieces of game state. They are contained in these directories:

+ [`foundation/scripts/managers/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/foundation/scripts/managers)
+ [`scripts/managers/`](https://github.com/Aussiemon/Vermintide-1-Source-Code/tree/master/scripts/managers)

## Entity component system
Inheritance doesn't work well for games.
It's more useful to think of game entitites as an bag of components.
See: http://cowboyprogramming.com/2007/01/05/evolve-your-heirachy/

```
aggro                           -- Enemy targeting.
ai                              -- Bot & enemy AI.
animation                       -- Animation.
area_damage                     -- Explosions.
attachment                      -- Weapons.
audio                           -- Playing audio.
behaviour                       -- Bot & enemy 
buff                            -- Buff handling.
camera                          --
cutscene                        --
damage                          -- Health, damage and healing systems.
darkness                        --
dialogues                       --
doors                           -- Doors? Doors.
fade                            --
first_person                    -- For units that have a first person unit.
hud                             --
interaction                     -- Interactable game entities.
inventory                       -- 
leaderboard                     -- UNUSED?
limited_item_track              -- System. Eg, barrel or statue events.
locomotion                      -- Movement system.
mission                         --
network                         --
objective_socket                -- Objective sockets for barrel and statuette events.
outlines                        -- Objective, ping, player and trueflight outlines.
pickups                         -- Pickup behaviour.
ping                            -- 
play_go_tutorial                --
projectile                      --
projectile_impact               --
projectile_locomotion           --
proximity                       --
round_started                   --
sound                           --
sound_environment               --
spawner                         --
statistics                      --
status                          --
transportation                  -- Used for moving platforms and elevators.
tutorial                        -- Used to implement the tutorial. (Yes, there is a tutorial.)
volumes                         --
weapon                          --
```

## Flow
Flow is a visual scripting system similar to Unreal Engine's blueprints.
Flow can execute Lua functions exposed as globals which usually start with `flow_*`.


## User interface

A Vector3-like table is a Lua table which contains three numbers. Eg, `{ 3, 4, 5 }`.

### Widgets

+ `scenegraph_id` _[string]_ The name of a node in the scenegraph.
+ `offset` _[table?]_ An offset of this widget relative to the position.
+ `element` _[table]_ A table with a single key, `passes`.
  + `passes` _[table]_ A list of [pass](#passes) definitions.
+ `content` _[table?]_
+ `style` _[table?]_

### Passes
An example:

```lua
{
    pass_type = "texture",
    texture_id = "texture_id",
    style_id = "texture_id",
    content_check_function = function (content, style)
        return style.color[1] > 0
    end,
},
```

+ `pass_type` _[string]_ The name of a pass defined in `UIPasses`.


### Renderer

### Scenegraph
A collection of trees (forest) of elements.
It's used to layout the elements.

Each `scene_object_data` has the following fields:

+ `parent` _[string]_
+ `horizontal_alignment` _[string]_ Can be `left`, `center` or `right`.
+ `vertical_alignment` _[string]_ Can be `top`, `center` or `bottom`.
+ `position` _[table]_
+ `size` _[table]_
+ `is_root` _[boolean?]_
+ `scale` _[string?]_
+ `is_static` _[boolean?]_

### Animations
WIP