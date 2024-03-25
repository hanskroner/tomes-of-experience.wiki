The settings for the different tomes can be configured by editing the ```tomes_of_experience.json5``` file in the ```config``` directory of the Minecraft instance.

It's possible to adjust the capacity, efficiency, and minimum experience level requirement of each tome. It's currently not possible to adjust the amount of points transferred by the tomes on each use.

The default settings look like this:

```json
{
	"minor_experience_points_capacity": 160,
	"minor_experience_points_efficiency": 0.9,
	"minor_minimum_level": 0,

	"lesser_experience_points_capacity": 315,
	"lesser_experience_points_efficiency": 0.9,
	"lesser_minimum_level": 0,

	"experience_points_capacity": 550,
	"experience_points_efficiency": 0.85,
	"minimum_level": 5,

	"greater_experience_points_capacity": 1395,
	"greater_experience_points_efficiency": 0.85,
	"greater_minimum_level": 10,

	"superior_experience_points_capacity": 2920,
	"superior_experience_points_efficiency": 0.9,
	"superior_minimum_level": 15,

	"major_experience_points_capacity": 5345,
	"major_experience_points_efficiency": 0.95,
	"major_minimum_level": 20
}
```

If [ModMenu](https://github.com/TerraformersMC/ModMenu) is present, the settings can also be adjusted in-game.