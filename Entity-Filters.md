Use Entity Filters to determine the type of entity.

# Any Entity Filter
```json
{
	"config": { },
	"type": "enhancedcelestials:any"
}
```
# By Entity Type Filter
* Filters an entity by its registry ID.
```json
{
	"config": {
		"id": "minecraft:ghast"
	},
	"type": "enhancedcelestials:by_type"
}
```

# By Type Tag Filter
* Filters an entity by any tag it's in.
```json
{
	"config": {
		"tag": "#minecraft:skeletons"
	},
	"type": "enhancedcelestials:by_tag"
}
```

# By Mob Category Filter
* Filters entities by their mob category.
```json
{
	"config": {
		"mob_category": "monster"
	},
	"type": "enhancedcelestials:by_mob_category"
}
```

# Multi Filter
* Filter comprised of other filters.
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
* Flips a filter.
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