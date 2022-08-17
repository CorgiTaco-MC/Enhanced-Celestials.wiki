Defines Mob Spawning properties.

* `spawn_category_multiplier` - A list of spawn multipliers defined by a mob's Mob Category.
* `lunar_spawn_settings` - Lunar Mob Spawn Info.
* `mob_effects` - Applies a [Mob Effect](https://github.com/CorgiTaco/Enhanced-Celestials/wiki/Mob-Effect) for the given [entity filter](https://github.com/CorgiTaco/Enhanced-Celestials/wiki/Entity-Filters).
* `blocks_sleeping` - If the [entity filter](https://github.com/CorgiTaco/Enhanced-Celestials/wiki/Entity-Filters) passes, sleeping is blocked.

## Example

```json
"mob_settings": {
	"blocks_sleeping": {
		"config": { },
		"type": "enhancedcelestials:any"
	},
	"lunar_spawn_settings": {
		"force_surface_spawning": true,
		"slimes_spawn_everywhere": false,
		"spawn_costs": { },
		"spawners": {
			"ambient": [],
			"axolotls": [],
			"creature": [],
			"misc": [],
			"monster": [],
			"underground_water_creature": [],
			"water_ambient": [],
			"water_creature": []
		},
		"use_biome_spawn_settings": true
	},
	"mob_effects": [],
	"spawn_category_multiplier": {
		"monster": 4.5
	}
},
```