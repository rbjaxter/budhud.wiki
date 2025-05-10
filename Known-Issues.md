## ⚠️ Confirmed TF2 Issues
These items are confirmed to be present within the default hud.

>[!WARNING]
> - The Baby Face's Blaster meter does not completely fill. ([#568](https://github.com/rbjaxter/budhud/issues/568))
> - When first opening "Matchmaking Settings" (ping control), the menu does not load but the screen will dim
> - When connecting to a server while already in a server, the loading bar appears in the center of the screen
> - The strange icon on the Flying Guillotine overlaps with the "Set Style" button
> - Casual/Competitive rank and level "flicker" when the main menu is opened.
>    - When using any `text-alignment` value that isn't `north-west`, the text will not appear correctly for a moment

>[!NOTE]
> - My game crashes during a server map change while using your hud
>    - It appears this happens when you use custom HUDs & graphics configs other than mastercoms
>    - A suggested fix is to make these command changes: `mod_load_anims_async 0`, `mod_load_mesh_async 0`, `mod_load_vcollide_async 0`
>    - If this does end up fixing it for you, please let me know in the Discord if you're in there & what config you were using!
>    - Solution from: https://www.teamfortress.tv/post/1098747/hud-related-crash
> - In the killcam, a rank medal will appear in the top left
>     - This often occurs when opening the scoreboard during death
> - New item alerts sometimes cannot be closed with the UI buttons
>     - This can be bypassed by pressing `ENTER`

>[!TIP]
> - Opening Engineer UI induces some FPS stuttering
>     - This can be (largely) fixed by setting this command in console: `vgui_cache_res_files 1`
>     - In the latest version of the HUD, this command is automatically set to `1`

## ❔ Unconfirmed TF2 Issues
These items are suspected to be present within the default hud

>[!WARNING]
> - When joining a game, stats sometimes appear overlapped with the name of the map
> - In MvM, opening the scoreboard while in the upgrade station causes boxes to form around text

## ⚠️ Confirmed budhud Issues
These items are confirmed to be issues caused by budhud.

>[!NOTE]
> All budhud issues that can be fixed have been fixed for now.