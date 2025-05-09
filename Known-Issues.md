## ⚠️ Confirmed TF2 Issues
These items are confirmed to be present within the default hud.
1. The Baby Face's Blaster meter does not completely fill. ([#568](https://github.com/rbjaxter/budhud/issues/568))

2. Opening Engineer UI induces some FPS stuttering

>[!TIP]
> This can be (largely) fixed by setting this command in console: `vgui_cache_res_files 1`
> In the latest version of the HUD, this command is automatically set to `1`

3. When first opening "Matchmaking Settings" (ping control), the menu does not load but the screen will dim.

4. When connecting to a server while already in a server, the loading bar appears in the center of the screen.

5. The strange icon on the Flying Guillotine overlaps with the "Set Style" button

6. Casual/Competitive rank and level "flicker" when the main menu is opened.

> [!WARNING]
> When using any `text-alignment` value that isn't `north-west`, the text will not appear correctly for a moment.

7. New item alerts sometimes cannot be closed with the UI buttons.

>[!TIP]
> This can be bypassed by pressing `ENTER`.

8. In the killcam, a rank medal will appear in the top left.

> [!WARNING]
> This has been confirmed to also happen with other HUDs, such as Toonhud. This most often happens when the scoreboard is opened during the killcam animations.

## ❔ Unconfirmed TF2 Issues
These items are suspected to be present within the default hud.
1. When joining a game, stats sometimes appear overlapped with the name of the map.

2. In MvM, opening the scoreboard while in the upgrade station causes boxes to form around text.

## ⚠️ Confirmed budhud Issues
These items are confirmed to be issues caused by budhud.

>[!NOTE]
> All budhud issues that can be fixed have been fixed for now.