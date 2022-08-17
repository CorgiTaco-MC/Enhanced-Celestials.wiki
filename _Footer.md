```json
{
	"client_settings": {
		"colorSettings": {
			"moonTextureBlendStrength": 1.0,
			"moonTextureColor": "ffff",
			"skyLightBlendStrength": 1.0,
			"skyLightColor": "ffff"
		},
		"moonSize": 40.0,
		"moonTextureLocation": "minecraft:textures/environment/moon_phases.png",
		"soundTrack": "enhancedcelestials:blue_moon"
	},
	"dimension_chances": {
		"minecraft:overworld": {
			"chance": 0.05,
			"min_number_of_nights_between": 20,
			"valid_moon_phases": [
				0
			]
		}
	},
	"drops": {
		"drop_enhancer": { }
	},
	"mob_settings": {
		"blocks_sleeping": {
			"config": {
				"filter": {
					"config": { },
					"type": "enhancedcelestials:any"
				}
			},
			"type": "enhancedcelestials:inverse"
		},
		"lunar_spawn_settings": {
			"force_surface_spawning": false,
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
		"mob_effects": [
			{
				"ambient": true,
				"amplifier": 4,
				"config": { },
				"duration_in_ticks": 1210,
				"effect": "minecraft:luck",
				"show_icon": false,
				"type": "enhancedcelestials:any",
				"visible": false
			}
		],
		"spawn_category_multiplier": { }
	},
	"text_components": {
		"endNotification": {
			"component": {
				"key": "enhancedcelestials.notification.super_blue_moon.set"
			},
			"type": "CHAT"
		},
		"name": {
			"key": "enhancedcelestials.name.super_blue_moon",
			"style": {
				"color": "55ffff"
			}
		},
		"startNotification": {
			"component": {
				"key": "enhancedcelestials.notification.super_blue_moon.rise",
				"style": {
					"color": "55ffff"
				}
			},
			"type": "CHAT"
		}
	}
}
```