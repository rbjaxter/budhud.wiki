## Description

This explains how to get the default main menu in budhud.

Please note the default menu will still use the HUD's font; to change the font used only in the menus would require an immense amount of work.

## Explanation
Delete, rename, or move the following files in `budhud/resource`:
* `gamemenu.res`

Delete, rename, or move the following files in `budhud/resource/ui`:
* `mainmenuoverride.res`
* `mainmenuplaylistentry.res`
* `pvprankpanel`
* `matchmakingcasualcriteria.res`
* `matchmakingcategorymappanel.res`
* `matchmakingcategorypanel.res`
* `matchmakingdashboard.res`
* `matchmakingdashboardcasualcriteria.res`
* `matchmakingcomp.res`
* `matchmakingcompaccess.res`
* `matchmakingmvmcriteria.res`
* `matchmakingmvmmodeselect.res`
* `matchmakingdashboardplaylist.res`
* `matchmakingdashboardpopup_newmatch.res`
* `matchmakingdashboardpopup_nextmapvoting.res`
* `matchmakingdashboardpopup_nextmapwinner.res`
* `matchmakingdashboardsidepanel.res`
* `matchmakinggrouppanel.res`
* `matchmakingpingpanel.res`
* `matchmakingtooltip.res`

These are the only files starting with `matchmaking` that you should keep (as they don't relate to the main menu):
* `matchmakingdashboardpopup_newmatch.res`
* `matchmakingdashboardpopup_nextmapvoting.res`
* `matchmakingdashboardpopup_nextmapwinner.res`