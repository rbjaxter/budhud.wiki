## ⚠️ Confirmed TF2 Issues
These items are confirmed to be present within the default hud.
>* When first opening "Matchmaking Settings" (ping control), the menu does not load but the screen will dim.

>* When connecting to a server while already in a server, the loading bar appears in the center of the screen.

>* The strange icon on the Flying Guillotine overlaps with the "Set Style" button

>* Opening Engineer UI induces some FPS stuttering

## ❔ Unconfirmed TF2 Issues
These items are suspected to be present within the default hud.
>* When joining a game, stats sometimes appear overlapped with the name of the map.

>* New item alerts sometimes cannot be closed with the UI buttons.
>
> 🔧 This can be bypassed by pressing `ENTER`.

>* In MvM, opening the scoreboard while in the upgrade station causes boxes to form around text.

>* ~The "Select Style" option in your character loadout doesn't correctly display styles.~ **Fixed**

>* In the killcam, a rank medal will appear in the top left.
>
> This has been confirmed to also happen with other HUDs, such as Toonhud. This most often happens when the scoreboard is open during the killcam.

## ⚠️ Confirmed budhud Issues
These items are confirmed to be issues caused by budhud.

>* Engineer / Spy UI appears in the top left
>
>This commonly happens to those using controllers when playing TF2, which is something I had not entirely anticipated. It is something I hope to fix in the future.

>* Casual/Competitive rank and level "flicker" when the main menu is opened.
>
>When the menu is loaded, the rank and stats first assume their default `text-alignment` before being updated to the correct version. Unfortunately, I don't know if there's anything I can do about this. I believe it's caused from using #base