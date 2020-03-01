## Description


## Enabling

1. Navigate to [`..\budhud\scripts\hudanimations_manifest.txt`](https://github.com/rbjaxter/budhud/blob/master/scripts/hudanimations_manifest.txt)
2. Decide which health and ammo type you'd like to use

* `bh_ammo_shadow`, `bh_health_shadow`: The shadow of the ammo and health will be animated when low/buffed _(default)_
* `bh_ammo_box`, `bh_health_box`: A box will appear behind the ammo and health and will be animated when low/buffed
* `bh_ammo_foreground`, `bh_health_foreground`: The ammo and health themselves will be animated when low/buffed

3. Uncomment the customization for both the health and ammo you intend to use and comment out the other two choices

## Example
If I wanted my health and ammo to be animated instead of the shadow, I would change it from ...
```
	////////////////////////////////////////////////////////////////////////////////////////////////////
	// Ammo Customizations
	// Only uncomment one line!
	////////////////////////////////////////////////////////////////////////////////////////////////////
	"file"		"scripts/bh_hudanimations/bh_ammo_shadow.txt"
//	"file"		"scripts/bh_hudanimations/bh_ammo_box.txt"
//	"file"		"scripts/bh_hudanimations/bh_ammo_foreground.txt"
	
	////////////////////////////////////////////////////////////////////////////////////////////////////
	// Health Customizations
	// Only uncomment one line!
	////////////////////////////////////////////////////////////////////////////////////////////////////
	"file"		"scripts/bh_hudanimations/bh_health_shadow.txt"
//	"file"		"scripts/bh_hudanimations/bh_health_box.txt"
//	"file"		"scripts/bh_hudanimations/bh_health_foreground.txt"
```

... to:
```
	////////////////////////////////////////////////////////////////////////////////////////////////////
	// Ammo Customizations
	// Only uncomment one line!
	////////////////////////////////////////////////////////////////////////////////////////////////////
//	"file"		"scripts/bh_hudanimations/bh_ammo_shadow.txt"
//	"file"		"scripts/bh_hudanimations/bh_ammo_box.txt"
	"file"		"scripts/bh_hudanimations/bh_ammo_foreground.txt"
	
	////////////////////////////////////////////////////////////////////////////////////////////////////
	// Health Customizations
	// Only uncomment one line!
	////////////////////////////////////////////////////////////////////////////////////////////////////
//	"file"		"scripts/bh_hudanimations/bh_health_shadow.txt"
//	"file"		"scripts/bh_hudanimations/bh_health_box.txt"
	"file"		"scripts/bh_hudanimations/bh_health_foreground.txt"
```

***