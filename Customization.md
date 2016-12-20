[<< Table of Contents](https://github.com/rbjaxter/budhud/wiki#table-of-contents)

## Modifying Colors
All of budhud's colors are controlled in `\budhud\resource\clientscheme.res`.

## Crosshairs
Custom crosshairs available can be viewed in `\budhud\@Customization\Custom Crosshairs`. You can find instructions there, as well. 

To enable a custom crosshair, navigate to the same area and open `bh_Crosshairs.res`.

### Damage Flash
Damage flash can be modified or disabled in `\budhud\resource\clientscheme.res`.

## Adding Custom Server Favorites
To add custom server favorites to the menu, navigate to `\budhud\resource\gamemenu.res` and change the IP under `command` as well as the description under `tooltip`. Additional information can be found in this file.

## Close Captions
This HUD supports the display of close captions to show who you damage above your ammo. Enable this by putting `closecaption 1` in console.

## Medic Rainbow Ubercharge
1. In `budhud\scripts\hudanimations_manifest.txt`, comment line 10 (add two //s to the front of the entry)
2. In `budhud\scripts\hudanimations_manifest.txt`, uncomment line 11 (remove the two //s)

## Uber Tracking
Notes: 
* Using any voicemenu will restart the counter
* Respawning will cause the counter to stop
* It will be shown on any class when enabled

1. In `budhud\scripts\hudanimations_manifest.txt`, uncomment line 13 (remove the two //s)

2. Set up this script in your autoexec to start the tracker:

> alias +uber_counter "voice_menu_1"

> alias -uber_counter "voice_menu_1"

> bind KEY +uber_counter

Credit: BenNZL and others in [this thread](http://teamfortress.tv/thread/17883/uber-tracking-hud-mod/?page=2#52)

## Streamer HUD
To disable all appearances of names, navigate to `\custom\budhud\` and change the folder named `_stream_` to `_stream`.


[<< Table of Contents](https://github.com/rbjaxter/budhud/wiki#table-of-contents)