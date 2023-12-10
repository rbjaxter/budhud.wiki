## Description
The animated gif on the main menu is enabled by default, but can be disabled.

## Appearance

![](https://i.imgur.com/nuHEMox.png)
_Picture Credit: [Spacecoreflake](https://github.com/Spacecoreflake)_

## Steps

1. Navigate to [`..\budhud\#customization\`](https://github.com/rbjaxter/budhud/tree/master/%23customization)
2. Move [`bh_menu_hidegif.res`](https://github.com/rbjaxter/budhud/blob/master/%23customization/bh_menu_hidegif.res) into the `_enabled` folder

To also disable the blue background (as seen in the above image:
1. Navigate to [`..\budhud\materials\console`](https://github.com/rbjaxter/budhud/tree/master/materials/console)
2. Delete `background_upward.vtf` and `background_upward_widescreen.vtf`

To enable the rotating holiday backgrounds:
1. Navigate to `..\budhud\_budhud\resource\ui`
2. Find the section named `Background`
3. Uncomment (remove the //'s) for that section