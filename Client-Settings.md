Client-side only settings.
 
Client settings have the following data fields:
* `color_settings` - Uses [Color Settings](https://github.com/CorgiTaco/Enhanced-Celestials/wiki/Color-Settings).
* `moon_size` - A decimal value, defaults to `20` if unspecified. Example: `20.0`.
* `moon_texture_location` - A string/text resource pack path to a moon texture, defaults to `minecraft:textures/environment/moon_phases.png` if unspecified. Example: `minecraft:textures/environment/moon_phases.png`.
* `sound_track` - A string/text resource location to a **registered internally** sound event.

## Example
```json
	"client_settings": {
		"color_settings": {
			"moon_texture_blend_strength": 0.6,
			"moon_texture_color": "ff0000",
			"skyLight_blend_strength": 0.6,
			"sky_light_color": "ff0000"
		},
		"moon_size": 20.0,
		"moon_texture_location": "minecraft:textures/environment/moon_phases.png",
		"sound_track": "enhancedcelestials:blood_moon"
	},
```