## Description
<kbd>![Default Main Menu](https://user-images.githubusercontent.com/509599/164997159-f3f78683-d504-4644-9f50-605f3857f96e.png)</kbd>

This explains how to get the default main menu in budhud.

Please note that this does not affect the backpack, shop, etc. The default menu will also still use the HUD's font; to change the font used specifically in the menus would require an immense amount of work. Also note that this is kind of a pain in the ass.

## Steps
Delete, rename, or move the following files in `budhud/resource`:
* `gamemenu.res`

Delete, rename, or move the following files in `..budhud/_budhud/resource/ui`:
* `mainmenuoverride.res`
* `mainmenuplaylistentry.res`
* `hudmatchsummary.res`
* `pvprankpanel.res`
* `pvpcomprankpanel.res`
* All of the files starting with `matchmaking`
    * `matchmakingcasualcriteria.res`
    * `matchmakingcategorymappanel.res`
    * `matchmakingcategorypanel.res`
    * `matchmakingdashboard.res`
    * `matchmakingdashboardcasualcriteria.res`
    * `matchmakingdashboardcomp.res`
    * `matchmakingdashboardcompaccess.res`
    * `matchmakingdashboardmvmcriteria.res`
    * `matchmakingdashboardmvmmodeselect.res`
    * `matchmakingdashboardplaylist.res`
    * `matchmakingdashboardpopup_newmatch.res`
        * (Optional) - Casual/Competitive "match found" popup
    * `matchmakingdashboardpopup_nextmapvoting.res`
        * (Optional) - Casual/Competitive next map voting popup
    * `matchmakingdashboardpopup_nextmapwinner.res`
        * (Optional) - Casual/Competitive next map decided popup
    * `matchmakingdashboardsidepanel.res`
    * `matchmakinggrouppanel.res`
    * `matchmakingpingpanel.res`
    * `matchmakingtooltip.res`

Delete, rename, or move the following files in `..budhud/_budhud/resource/ui/econ`:
* `genericnotificationtoast.res`
* `genericnotificationtoastmainmenu.res`
* `notificationspresentpanel.res`
* `notificationtoastcontrol.res`

Delete or comment out (put `//` in front of each line)` the following section in `budhud/scripts/bh_hudanimations/bh_general.txt`:
* https://github.com/rbjaxter/budhud/blob/master/scripts/bh_hudanimations/bh_general.txt#L112-L121
* https://github.com/rbjaxter/budhud/blob/master/scripts/bh_hudanimations/bh_general.txt#L282-L346
* These are the specific animation names, if the above link becomes outdated:
    * `event CompetitiveGame_ShowPvPRankPanel`
    * `event CasualCategory_Selected`
    * `event CasualCategory_NotSelected`
    * `event HasNotificationsBlink`
    * `event HasNotificationsBlinkLoop`
    * `event HasNotificationsBlinkStop`
    * `event NotificationsPresentBlink`
    * `event NotificationsPresentBlinkLoop`
    * `event NotificationsPresentBlinkStop`