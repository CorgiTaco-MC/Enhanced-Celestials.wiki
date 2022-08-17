Defines Mob Spawning properties.

* `spawn_category_multiplier` - A list of spawn multipliers defined by a mob's Mob Category.
* `lunar_spawn_settings` - Lunar Mob Spawn Info.
* `mob_effects` - Applies a Mob Effect for the given entity filter.
* `blocks_sleeping` - If the entity filter passes, sleeping is blocked.

## Example
```json
"lunar_spawn_settings": {
			"force_surface_spawning": true,
			"slimes_spawn_everywhere": false,
			"spawn_costs": { },
			"mob_spawn_settings": {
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
```