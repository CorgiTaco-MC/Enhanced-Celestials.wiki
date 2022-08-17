Client-side only settings.
 
Client settings have the following data fields:
* `color_settings` - Uses [Color Settings](https://github.com/CorgiTaco/Enhanced-Celestials/wiki/Color-Settings).
* `moon_size` - A decimal value, defaults to `20` if unspecified. Example: `20.0`.
* `moon_texture_location` - A string/text resource pack path to a moon texture, defaults to `minecraft:textures/environment/moon_phases.png` if unspecified. Example: `minecraft:textures/environment/moon_phases.png`.
* `sound_track` - A string/text resource location to a **registered internally** sound event.

## Example
```json
"color_settings": {
	"moonTextureBlendStrength": 0.6,
	"moonTextureColor": "ff0000",
	"skyLightBlendStrength": 0.6,
	"skyLightColor": "ff0000"
}
```