[<< Table of Contents](https://github.com/rbjaxter/budhud/wiki#table-of-contents)

# Table of Contents: Customization
1. [HUD Colors](https://github.com/rbjaxter/budhud/wiki/Customization#modifying-colors)
2. [Custom Crosshairs](https://github.com/rbjaxter/budhud/wiki/Customization#crosshairs)
3. [Custom Server Favorites](https://github.com/rbjaxter/budhud/wiki/Customization#adding-custom-server-favorites)
4. [Closed Captions](https://github.com/rbjaxter/budhud/wiki/Customization#closed-captions)
5. [Medic Rainbow Charge](https://github.com/rbjaxter/budhud/wiki/Customization#medic-rainbow-ubercharge)
6. [Uber Tracking](https://github.com/rbjaxter/budhud/wiki/Customization#uber-tracking)
7. [Streamer HUD](https://github.com/rbjaxter/budhud/wiki/Customization#streamer-hud)
8. [Custom User HUDs](https://github.com/rbjaxter/budhud/wiki/Customization#custom-user-huds)

## Modifying Colors
All of budhud's colors are controlled in `\budhud\resource\clientscheme.res`.

## Crosshairs
Custom crosshairs available can be viewed in `\budhud\@Customization\Custom Crosshairs`. You can find instructions there, as well. 

To enable a custom crosshair, navigate to the same area and open `bh_Crosshairs.res`.

### Damage Flash
Damage flash can be modified or disabled in `\budhud\resource\clientscheme.res`.

## Adding Custom Server Favorites
To add custom server favorites to the menu, navigate to `\budhud\resource\gamemenu.res` and change the IP under `command` as well as the description under `tooltip`. Additional information can be found in this file.

## Closed Captions
This HUD supports the display of closed captions ("or close captions") to show who you damage above your ammo. Enable this by putting `closecaption 1` in console.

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

## Custom User HUDs
Some users prefer their HUD to look slightly different from the core HUD, and their versions of the HUD can be found in `\budhud\#Users\`. 

To enable one of these versions of the HUD:

1. Navigate to `\budhud\#Users\`
2. Find the name of the person whose HUD you'd like to use and remove the underscore from the end of the name of the folder. For instance, `Dane_` would become `Dane`. 

They may also have custom colors enabled as well. To enable these:

1. Navigate to `\budhud\resource\`
2. Remove the underscore from the end of the name of their clientscheme file. For instance, `Dane_clientscheme_.res` would become `Dane_clientscheme.res`.

The core HUD must be installed the same either way (see [HUD Installation](https://github.com/rbjaxter/budhud/wiki/Installation) for more information).

[<< Table of Contents](https://github.com/rbjaxter/budhud/wiki#table-of-contents)