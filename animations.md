# Custom Units with Custom Animations

## Preparing Workspace and Assets

- Create a [custom unit](https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Framework/wiki/units), using a material that has [skinning](https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Framework/wiki/materials#animated_materials) (to be documented) enabled. 
    - **Note:** It is currently recommended that you use a material already in game and just replace its textures with your custom ones. See [Material Hijack](https://github.com/dalokraff/Material-Hijack) for more info on this process.
- Create separate files for each animation you wish to apply to your custom unit.

### Defining Bones

- In the same folder level as your `<name-of-unit>.unit` file, create a file called `<name-of-unit>.bones`

#### <name-of-unit>.bones

```sjson
bones = [
    "bone-name-1",
    "bone-name-2",
    ...
    "bone-name-last"
]

lod_levels = [
    100
    50
    10
    ...
]
```
- Under the `bones` list, include the names of all the bones used in your animation.
    - While an animation does not need to use all the bones in the provided 3D model, it does have to list all bones used in any animation assets you want your unit to use.
    - Bones should be listed roughly in order of importance (e.g. hips, spine, and thigh bones first; finger and toe bones last).
- The `lod_levels` list is used to define the number of bones animated at each LOD level of the `<name-of-unit>.unit`.
    - Each number `n` means that the first `n` bones in the `bones` list will be animated. They should be in decreasing order.
    - For example, if you have `lod_levels = [10 5 3]`, the first 10 bones in your `bones` list will be animated at the highest quality LOD. At the second highest LOD, the first 5 bones will be animated, etc.

### Creating an Animation File

- Under the same folder (it can also be a subfolder) as your `<name-of-unit>.unit` file, place your animation asset. This asset could be either in the FBX or BSI file format.
- At the same folder level as your animation asset, create a `<animation-asset-name>.anim` file.
- You will need to create a new `.anim` file for every new animation you wish to add.

#### <animation-asset-name>.anim

```sjson
bones = "units/<name-of-unit>"
tolerance = {
	"" = [
		0.01
		0.01
		0.01
		false
		false
	]
}
```
**Note:** No idea what the values in tolerance are for except one of them has to deal with Hermite curve tolerance
**Note 2:** Post Necromancer update it is necessary for the third item in the `tolerance` list to be a float, in older versions of Vermintide 2 and in Vermintide 1 this is not the case.

### Creating Statemachine

- Under the same folder level as your `<name-of-unit>.unit` create a file called `<name-of-unit>.state_machine`

#### <name-of-unit>.state_machine

```sjson
bones = "units/<name-of-unit>"
events = {
}
layers = [
    {
        default_state = "base/idle"
        states = [
        ]
    }
]

ragdolls = {
	ragdoll = {
		actors = [
		]
		keyframed = [
		]
	}
}
variables = {
}
```

- `events = {}` should contain the name of all the animation events you wish to define in this state machine
    ```sjson
    events = {
        ragdoll = {}
        idle = {}
        my_event_1 = {}
    }
    ```
- `layers = []` is a list of all the animation layers this state machine has
    ```sjson
    layers = [
        {
            // layer 0
            default_state = "base/idle"
            states = []
        }
        {
            // layer 1
            default_state = "base/idle"
            states = []
        }
        ...
    ]
    ```
    - `states = []` is a list of all animation states that can be transitioned to with int the current layer
    - **Note:** state name and event name will be used interchangeably here
        ```sjson
            states = [
                {
                    // state 0
                    animations = [
                        "animation-asset-name"
                    ]
                    name = "base/my_event_1"
                    root_driving = "ignore"
                    speed = "1"
                    state_type = "regular"
                    transitions = []
                }
                ...
            ]
        ```
        - `animations = []` is a list of all the possible animations that this state performs when entered.
        - The order animations are listed here is the order in which the animations are played (the first animation is always played first when this event is trigged unless `randomization_type` is chosen).
        ```sjson
        animations = [
            "animation-asset-name",
            "another-animation-asset-name",
        ]
        ```
        - `transitions = []` is a list of all animation states the current animation state can transition to and how to transition
        ```sjson
        transitions = [
            {
                // transition 0
                {
                    blend_time = 0.5
                    event = "my_event_1"
                    mode = "direct"
                    on_beat = ""
                    to = "base/my_event_1"
                }
            }
            {
                // transition 1
                {
                    blend_time = 0.5
                    event = "idle"
                    mode = "direct"
                    on_beat = ""
                    to = "base/idle"
                }
            }
            ...
        ]
        ```

#### Setting the Statemachine in Unit

- Inside of your `<name-of-unit>.unit` add a line
    ```animation_state_machine = "units/<name-of-unit>"```