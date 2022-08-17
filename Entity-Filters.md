Use Entity Filters to determine the type of entity.

# Any Entity Filter
```json
{
	"config": { },
	"type": "enhancedcelestials:any"
}
```
# By Entity Type Filter
```json
{
	"config": {
		"id": "minecraft:ghast"
	},
	"type": "enhancedcelestials:by_type"
}
```

# By Type Tag Filter
```json
{
	"config": {
		"tag": "#minecraft:skeletons"
	},
	"type": "enhancedcelestials:by_tag"
}
```

# By Mob Category Filter
```json
{
	"config": {
		"mob_category": "monster"
	},
	"type": "enhancedcelestials:by_mob_category"
}
```

# Multi Filter
```json
{
	"config": {
		"filters": [
			{
			  "config": {
				"mob_category": "monster"
			  },
			  "type": "enhancedcelestials:by_mob_category"
			},
			{
			  "config": {
				"id": "minecraft:ghast"
			  },
			  "type": "enhancedcelestials:by_type"
			}
		]
	},
	"type": "enhancedcelestials:multi"
}
```

# Inverse Filter
```json
{
	"config": {
		"filter": {
			"config": {
				"tag": "#minecraft:skeletons"
			},
			"type": "enhancedcelestials:by_tag"
		}
	}
	"type": "enhancedcelestials:inverse"
}
```