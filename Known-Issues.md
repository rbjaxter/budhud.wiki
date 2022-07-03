## ⚠️ Confirmed TF2 Issues
These items are confirmed to be present within the default hud.
>* When first opening "Matchmaking Settings" (ping control), the menu does not load but the screen will dim.

>* When connecting to a server while already in a server, the loading bar appears in the center of the screen.

>* The strange icon on the Flying Guillotine overlaps with the "Set Style" button

>* Casual/Competitive rank and level "flicker" when the main menu is opened.
>
>When using any `text-alignment` value that isn't `north-west`, the text will not appear correctly for a moment. Unfortunately there's nothing I can do since the menu UI is entirely based around being centered.

## ❔ Unconfirmed TF2 Issues
These items are suspected to be present within the default hud.
>* When joining a game, stats sometimes appear overlapped with the name of the map.

>* New item alerts sometimes cannot be closed with the UI buttons.
>
> 🔧 This can be bypassed by pressing `ENTER`.

>* In MvM, opening the scoreboard while in the upgrade station causes boxes to form around text.

>* In the killcam, a rank medal will appear in the top left.
>
> This has been confirmed to also happen with other HUDs, such as Toonhud. This most often happens when the scoreboard is open during the killcam.

## ⚠️ Confirmed budhud Issues
These items are confirmed to be issues caused by budhud.

>* Engineer / Spy UI appears in the top left
>
>~This commonly happens to those using controllers when playing TF2, which is something I had not entirely anticipated. It is something I hope to fix in the future.~
>This is currently being fixed, and may be fixed as of you reading this

>* Opening Engineer UI induces some FPS stuttering
>
>This is likely due to the improper (over) usage of #base for these elements, and is something I hope to clean up in the future.