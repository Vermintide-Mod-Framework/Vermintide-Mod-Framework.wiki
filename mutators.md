# Mutators

A mutator is a mod that alters gameplay aspects. This can be adjusting enemy parameters or creating a new game mode altogether.
For your mod to be treated as a mutator, it must set the `is_mutator` property to `true` inside the mod data file.

!> **Mutator support for Vermintide 2 is not yet implemented.** This is a planned feature that will come in a future VMF release.


<!--========================================================================-->
## Properties
Mutators can declare a `mutator_settings` table inside [Mod data](mod-data.md) with the following properties. All properties are optional.


<!--========================================================================-->
### `short_title`
+ Type: _[string]_
+ Default: `mod.name`

A short title that will appear in the game browser.


<!--========================================================================-->
### `difficulty_levels`
+ Type: _[table]_
+ Default: _all difficulties_

Difficulty levels compatible with this difficulty, according to this table:


| Difficulty name       | Vermintide 1  | Vermintide 2      |
| -                     | -             | -                 |
| `easy`                | Easy          | N/A               |
| `normal`              | Normal        | Recruit           |
| `hard`                | Hard          | Veteran           |
| `harder`              | Nightmare     | Champion          |
| `hardest`             | Cataclysm     | Legend            |
| `cataclysm`           | N/A           | Catacylsm (WoM)   |
| `survival_hard`       | Veteran       | N/A               |
| `survival_harder`     | Champion      | N/A               |
| `survival_hardest`    | Heroic        | N/A               |


<!--========================================================================-->
### `dice`
+ Type: _[table]_
+ Default: `{ grims = 0, tomes = 0, bonus = 0 }`

Extra dice that the mod awards.

The amount of dice should be proportional to the difficulty of the mutator.
Here's a calculator that can help you choose an adequate amount: https://anydice.com/program/11a16
Note that no extra dice can be perfectly adequate for most mutators.


<!--========================================================================-->
### `incompatible_with_all`
+ Type: _[boolean]_
+ Default: `false`

> See [compatibility checking](#compatibility-checking) for more information.

If set to `true`, this mutator cannot be enabled alongside other mutators.


<!--========================================================================-->
### `compatible_with_all`
+ Type: _[boolean]_
+ Default: `false`

> See [compatibility checking](#compatibility-checking) for more information.

If set to `true`, this mutator can be enabled alongside other mutators.


<!--========================================================================-->
### `incompatible_with`
+ Type: _[table]_
+ Default: `{}`

> See [compatibility checking](#compatibility-checking) for more information.

Which mutators its incompatible with. This option is a list of strings of the internal names of the mutators.


<!--========================================================================-->
### `compatible_with`
+ Type: _[table]_
+ Default: `{}`

> See [compatibility checking](#compatibility-checking) for more information.

Which mutators its compatible with. This option is a list of strings of the internal names of the mutators.


<!--========================================================================-->
### `enable_before_these`
+ Type: _[table]_
+ Default: `{}`

> See [compatibility checking](#compatibility-checking) for more information.

Which mutators it must be enabled before. This option is a list of strings of the internal names of the mutators.


<!--========================================================================-->
### `enable_after_these`
+ Type: _[table]_
+ Default: `{}`

> See [compatibility checking](#compatibility-checking) for more information.

Which mutators it must be enabled after. This option is a list of strings of the internal names of the mutators.

## Example

```lua
-- FILE: ./scripts/mods/my_mutator/my_mutator_data.lua
return {
    --[[ other mod data ]]
    mutator_settings = {
        short_title = "My Mutator",
        difficulty_levels = {
            "hardest",
            "survival_hardest",
        },
        dice = {
            grims = 0,
            tomes = 1,
            bonus = 0,
        },
        incompatible_with_all = true,
        compatible_with_all = true,
        incompatible_with = {
            "stormvermin_mutation",
        },
        compatible_with = {
            "deathwish",
        },
        enable_before_these = {
            -- Empty
        },
        enable_after_these = {
            "deathwish",
        },
    },
}
```

<!--========================================================================-->
## Compatibility checking

Given two mutators A and B, their compatibility is checked according to the following table:

| Condition                             | Property checked         | Result   |
| -                                     | -                        | -        |
| Is A/B incompatible with B/A?         | `incompatible_with`      | false    |
| Is A/B compatible with B/A?           | `compatible_with`        | true     |
| Are any compatible with everything?   | `compatible_with_all`    | true     |
| Are any incompatible with everything? | `incompatible_with_all`  | false    |
| None of the other conditions apply    |                          | true     |

A rule of thumb is: _blacklists have priority over whitelists_.
