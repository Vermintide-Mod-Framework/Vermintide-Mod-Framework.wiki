# Mutators

A mutator is a mod that alters gameplay aspects. This can be adjusting enemy parameters or creating a new game mode altogether.
For your mod to be treated as a mutator, it must set the `is_mutator` property to `true` inside the mod data file.


## Mutator settings

Mutators have some extra options available to them.

<!--========================================================================-->
### short_title
+ Type: `string`
+ Default: `mod.name`

A short title that will appear in the game browser.

<!--========================================================================-->
### difficulty_levels
+ Type `table`
+ Default: _all difficulties_

Difficulty levels compatible with this difficulty, according to this table:


| Difficulty name       | Vermintide 1  | Vermintide 2  |
| --------------------- | ------------- | ------------- |
| `easy`                | Easy          | N/A           |
| `normal`              | Normal        | Recruit       |
| `hard`                | Hard          | Veteran       |
| `harder`              | Nightmare     | Champion      |
| `hardest`             | Cataclysm     | Legend        |
| `survival_hard`       | Veteran       | N/A           |
| `survival_harder`     | Champion      | N/A           |
| `survival_hardest`    | Heroic        | N/A           |


<!--========================================================================-->
### dice
+ Type `table`
+ Default: `{ grims = 0, tomes = 0, bonus = 0 }`

Extra dice that the mod awards.

### incompatible_with_all
+ Type: `boolean`
+ Default: `false`

If set to `true`, this mod cannot be activate with any other mutator.


### compatible_with_all
+ Type: `boolean`
+ Default: `false`

If set to `true`, this mod will be activate with any other mutator.

### incompatible_with
+ Type: `table`
+ Default: `{}`

### compatible_with
+ Type: `table`
+ Default: `{}`

### enable_before_these
+ Type: `table`
+ Default: `{}`

### enable_after_these
+ Type: `table`
+ Default: `{}`


## Example

```lua
-- FILE: ./scripts/mods/my_mutator/my_mutator_data.lua
return {
    -- ... other options ...
    mutator_settings = {
        dice = {
            grims = 0,
            tomes = 0,
            bonus = 0,
        },
        short_title = "My Mutator",
        difficulty_levels = {
            "hardest",
            "survival_hardest",
        }
        incompatible_with_all = true,
        compatible_with_all = true,
        incompatible_with = {
            "stormvermin_mutation"
        },
        compatible_with = {
            "deathwish"
        },
        enable_before_these = {

        },
        enable_after_these = {
            "deathwish"
        },
    },
}
```

## Compatibility checking

Given two mutators A and B, their compatibility is checked according to the following table:

| Condition                                         | Property checked          | Result    |
| ------------------------------------------------- | ------------------------- | --------- |
| Is A incompatible specifically with B?            | `incompatible_with`       | false     |
| Is B incompatible specifically with A?            | `incompatible_with`       | false     |
| Is A compatible specifically with B?              | `compatible_with`         | true      |
| Is B compatible specifically with A?              | `compatible_with`         | true      |
| Are any of them compatible with everything?       | `compatible_with_all`     | true      |
| Are any of them incompatible with everything?     | `incompatible_with_all`   | false     |