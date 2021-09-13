# Prerequisites
- Font of your choice (OTF or TTF font file extensions should both work)

# Information
This guide is primarily geared towards a HUD that has a traditional file structure. A majority of huds use this traditional file structure, but some HUDs (such as budhud) have files in different locations than this guide will show (generally for organizational purposes).

_To see the full size of an image in this guide, right click on the image > Open image in new tab_

## Known Variations
I may(tm) add known hud file structure variations below if I'm not lazy. More than likely, you can skip this section and go to the [Guide](https://github.com/rbjaxter/budhud/wiki/Adding---Replacing-Custom-Fonts#guide).

For budhud:
- (Step 1) Font file location: `\budhud\resource\fonts\font-latosemibold-original.ttf`
- (Step 3) `CustomFontFiles` clientcheme location: `budhud\resource\clientscheme\clientscheme_fontentries.res`
- (Step 4) `Fonts` clientscheme location: `\budhud\resource\fonts\clientscheme_lato.res`

# Guide

## Step 1
Download, extract, and then move your font into your HUD's `resource` folder.

Example Path: `C:\Program Files (x86)\Steam\steamapps\common\Team Fortress 2\tf\custom\my_example_hud\resource`

![01 - Download and Move Font](https://user-images.githubusercontent.com/509599/110182293-60230500-7dc1-11eb-9b81-4944f1742ce5.png)

## Step 2
Check the font's properties to determine its true name.

- The internal name of the font may not match the name of the font file itself

This can be found by opening the font in Windows Font Viewer...

![02a - Windows Font Viewer](https://user-images.githubusercontent.com/509599/110182445-9e202900-7dc1-11eb-8eda-16c215f74a18.png)

...or by right clicking on the font, going to `Properties`, and then the `Details` tab.

![02B - Properties - Details](https://user-images.githubusercontent.com/509599/110183131-10ddd400-7dc3-11eb-9c9e-a7c8f0905119.png)

## Step 3
Load the font by adding it to the `CustomFontFiles` section of the clientscheme, at the bottom of the file.

Example Path: `C:\Program Files (x86)\Steam\steamapps\common\Team Fortress 2\tf\custom\my_example_hud\resource\clientscheme.res`

![03 - Load font in Clientscheme](https://user-images.githubusercontent.com/509599/110183746-68307400-7dc4-11eb-9800-aab7336dd9ec.png)

## Step 4
Create a definition for your font by adding it to the `Fonts` section of the clientscheme.

Example Path: `C:\Program Files (x86)\Steam\steamapps\common\Team Fortress 2\tf\custom\my_example_hud\resource\clientscheme.res`

![04 - Add font entry to clientscheme](https://user-images.githubusercontent.com/509599/110185227-a75fc480-7dc6-11eb-9d2d-5b979a58cd26.png)

## Step 5
Find the element whose font you'd like to change.

- The following hierarchy tree can be used to find element names by using the following console command: `sv_cheats 1; vgui_drawtree 1`
- Drawtree is hecka good and will save your ass, if you're serious about HUD editing you'll want to learn to use it as is shown below
- Drawtree will not always point you to the _exact_ file name, so be prepared to use common sense at times (even in this example, `HudPlayerHealth` is nested within `HudPlayerStatus`, but `HudPlayerHealth` is actually its own hud file)

![05 - Find the name of the element you want to change](https://user-images.githubusercontent.com/509599/110185599-a1b6ae80-7dc7-11eb-8fea-2ab4e053f353.png)

## Step 6
Open the file relating to the element you found in step 5, search for the section name, and add your new font definition.

Example Path: `C:\Program Files (x86)\Steam\steamapps\common\Team Fortress 2\tf\custom\my_example_hud\resource\ui\hudplayerhealth.res`

![06 - Add your font definition](https://user-images.githubusercontent.com/509599/110186179-4980ac00-7dc9-11eb-9b2d-679eb050ca2f.png)

## Step 7 
Advanced font entry information: maybe eventually (tm)