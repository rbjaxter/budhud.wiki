[<< Table of Contents](https://github.com/rbjaxter/budhud/wiki)


***


# Table of Contents: Customization
1. [HUD Colors](https://github.com/rbjaxter/budhud/wiki/Customization#modifying-colors)
2. [Custom Crosshairs](https://github.com/rbjaxter/budhud/wiki/Customization#crosshairs)
3. [Custom Server Favorites](https://github.com/rbjaxter/budhud/wiki/Customization#adding-custom-server-favorites)
4. [Closed Captions](https://github.com/rbjaxter/budhud/wiki/Customization#closed-captions)
5. [Medic Rainbow Charge](https://github.com/rbjaxter/budhud/wiki/Customization#medic-rainbow-ubercharge)
6. [Uber Tracking](https://github.com/rbjaxter/budhud/wiki/Customization#uber-tracking)
7. [Streamer HUD](https://github.com/rbjaxter/budhud/wiki/Customization#streamer-hud)
8. [Custom User HUDs](https://github.com/rbjaxter/budhud/wiki/Customization#custom-user-huds)
9. [Transparent Viewmodels](https://github.com/rbjaxter/budhud/wiki/Customization/#transparent-viewmodels)
10. [Health Cross](https://github.com/rbjaxter/budhud/wiki/Customization#player-health-cross)
11. [Uber Near Crosshair](https://github.com/rbjaxter/budhud/wiki/Customization#uber-percentage-near-crosshair)
12. [Health Buff/Low HP Animation](https://github.com/rbjaxter/budhud/wiki/Customization#health-bufflow-hp-animation)


***


## Modifying Colors
All of budhud's colors are controlled in `\budhud\resource\clientscheme_colors.res`.

## Crosshairs
Custom crosshairs available can be viewed in `\budhud\@Customization\Crosshair Screenshots`.

### whayay's Crosshair
1. Navigate to `\budhud\#customization\Crosshair Screenshots\whayay's crosshairs.png`. 
2. Note the letter or number below the crosshair you would like to use.
3. Navigate to `\budhud\#customization\_enabled` and open `bh_Crosshairs.res`.
4. Find the section titled "whayay_crosshair" and change the letter next to `labelText` to whatever letter you chose from the screenshot.
5. Set `visible` and `enabled` to 1.

### Knuckles' Crosshair
1. Navigate to `\budhud\#customization\Crosshair Screenshots\Knuckles' Crosshairs.png`. 
2. Note the letter or number below the crosshair you would like to use.
3. Navigate to `\budhud\#customization` and open `bh_Crosshairs.res`.
4. Find the section titled "knuckles_crosshair" and change the letter next to `labelText` to whatever letter you chose from the screenshot.
5. Set `visible` and `enabled` to 1.

### Fog's Crosshair
1. Navigate to `\budhud\#customization\Crosshair Screenshots\Fog's crosshairs.png`. 
2. Note the letter below the crosshair you would like to use.
3. Navigate to `\budhud\#customization` and open `bh_Crosshairs.res`.
4. You'll have to look below the section titled "Fog's Crosshairs" and find the section that has the same labelText as the number or letter of the crosshair you chose
5. Once you find it, you'll have to set `visible` and `enabled` to 1.
6. Move `bh_Crosshairs.res` into `_enabled`.

Credits (crosshairs):
whayay, fog, garm3n, konr, Knuckles

### Damage Flash
Damage flash can be modified or disabled in `\budhud\resource\clientscheme_colors.res`.

## Adding Custom Server Favorites
To add custom server favorites to the menu, navigate to `\budhud\resource\gamemenu.res` and change the IP under `command` as well as the description under `tooltip`. Additional information can be found in this file.

## Closed Captions
This HUD supports the display of closed captions to show who you damage above your ammo. Enable this by putting `closecaption 1` in console.

## Medic Rainbow Ubercharge
1. In `budhud\scripts\hudanimations_manifest.txt`, uncomment line 11 (remove the two //s)

## Uber Tracking - DISABLED (causes stuttering)
Notes: 
* Using any voicemenu will restart the counter
* Respawning will cause the counter to stop
* It will be shown on any class when enabled

1. In `\budhud\#customization`, move `bh_UberTracking.res` into `_enabled`.

2. Set up this script in your autoexec to start the tracker:

> alias +uber_counter "voice_menu_1"

> alias -uber_counter "voice_menu_1"

> bind KEY +uber_counter

Credit: BenNZL and others in [this thread](http://teamfortress.tv/thread/17883/uber-tracking-hud-mod/?page=2#52)

## Streamer HUD
To disable all appearances of names, navigate to `\custom\budhud\` and change the folder named `_stream_` to `_stream`.

## Custom User HUDs
Some users prefer their HUD to look slightly different from the core HUD, and their versions of the HUD can be found in `\budhud\#users\`. 

To enable one of these versions of the HUD:

1. Navigate to `\budhud\#users\`
2. Find the name of the person whose HUD you'd like to use and remove the underscore from the end of the name of the folder. For instance, `Dane_` would become `Dane`. 

They may also have custom colors enabled as well. To enable these:

1. Navigate to `\budhud\resource\`
2. Remove the underscore from the end of the name of their clientscheme file. For instance, `Dane_clientscheme_.res` would become `Dane_clientscheme.res`.

The core HUD must be installed the same either way (see [HUD Installation](https://github.com/rbjaxter/budhud/wiki/Installation) for more information).

## Transparent Viewmodels
NOTE: Does NOT work with dx8 users, only dx9.

1. Navigate to `\budhud\#customization`
* If on Windows, drag `bh_transparentviewmodels_windwos.res` into `_enabled`
* If on Mac, drag `bh_transparentviewmodels_mac.res` into `_enabled`

If you experience issues with the viewmodels not working, enter this into your console: `exec bh_TransparentViewmodels.cfg`. This will set various commands necessary for transparent viewmodels to work. You can view this config in `\budhud\cfg`.

Some people have luck with this working without these commands being entered, so I would try it without them added first.

### Credit:
komorebi and JarateKing from http://teamfortress.tv/thread/21928/transparent-viewmodels-in-any-hud

## Player Health Cross
The player health cross can be enabled by navigating to `\budhud\#customization` and dragging `bh_HealthCross.res` into `_enabled`.

## Uber Percentage Near Crosshair
Uber percentage near crosshair can be enabled by navigating to `\budhud\#customization` and dragging `bh_UberNearCrosshair.res` into `_enabled`. Note that this doesn't work properly with the Vaccinator.

## Health Buff/Low HP Animation
If you prefer the health on top of the shadow being animated, navigate to `\budhud\scripts\hudanimations_manifest.txt` and uncomment line 9 (remove the two //s).

***


[<< Table of Contents](https://github.com/rbjaxter/budhud/wiki)