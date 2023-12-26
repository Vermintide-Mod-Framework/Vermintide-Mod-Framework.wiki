# Adding Units to a Level

## Add a Physics Object

We can add some ground to stand on by taking the the cube created in the [units](units.md) tutorial and adding it to the level's `unit = []` definitions.  Make sure you've enabled the physics actor for your unit.  The scale (scl) of this unit is deliberately chosen for use in the [navmesh](Navmesh.md) guide.
```sjson
{
	cameras = {
	}
	data = {
	}
	id = ""
	lights = {
	}
	material = ""
	materials = {
	}
	name = "cube"
	pos = [
		0,
		0,
		0
	]
	rot = [
		0
		0
		0
		0
	]
	scl = [
		24
		32
		5
	]
	type = "units/cube"
}
```
![custom_level_01](https://github.com/Vermintide-Mod-Framework/Vermintide-Mod-Framework/assets/87997987/ef50d99f-584b-454f-91bb-c98cc2b0e334)

## Add a Light
#TODO
```sjson
{
	cameras = {
	}
	data = {
		"light_baking.enabled" = false
	}
	id = ""
	lights = {
		omni = {
			baked = false
			box_max = [
				10
				10
				10
			]
			box_min = [
				-10
				0
				-10
			]
			cast_shadows = true
			color = [
				100
				100
				100
			]
			falloff_end = 15
			falloff_exponent = 0.1
			falloff_start = 10
			intensity = 150
			material = ""
			spot_angle_end = 1
			spot_angle_start = 0
			type = "directional"
		}
	}
	material = ""
	materials = {
	}
	name = "light"
	pos = [
		0
		0
		15
	]
	rot = [
		0
		0
		0
		0
	]
	scl = [
		1
		1
		1
	]
	type = "core/units/light"
}
```

## Add a Skydome
#TODO