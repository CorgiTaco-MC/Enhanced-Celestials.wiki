Taken from: https://minecraft.fandom.com/wiki/Biome/JSON_format
![image](https://user-images.githubusercontent.com/66983020/185040108-38d3d59c-4d1e-4333-8c42-ce06c062cac2.png)


![image](https://user-images.githubusercontent.com/66983020/185040075-d2926a8e-91f4-460b-974d-16d0a68068af.png)


## Example
```json
"mob_spawn_settings": {
	"spawners": {
		"ambient": [],
		"axolotls": [],
		"creature": [],
		"misc": [],
		"monster": [
			{
			   "type": "minecraft:spider",
          		   "weight": 100,
          		   "minCount": 4,
	 		   "maxCount": 4
			},
			{
			  "type": "minecraft:zombie",
			  "weight": 95,
			  "minCount": 4,
			  "maxCount": 4
			}
		],
		"underground_water_creature": [],
		"water_ambient": [],
		"water_creature": []
	},
	"spawn_costs": {
		"minecraft:skeleton": {
			"energy_budget": 0.7,
			"charge": 0.15
		}
	},
	"creature_spawn_probability": 1.0
}
```