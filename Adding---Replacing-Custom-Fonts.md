# Prerequisites
- Font of your choice (OTF or TTF font file extensions should both work)

# Information
This guide is primarily geared towards a HUD that has a traditional file structure. A majority of huds use this traditional file structure, but some HUDs (such as budhud) have files in different locations than this guide will show (generally for organizational purposes).

_To see the full size of an image in this guide, right click on the image > Open image in new tab_

## Known Variations
budhud:
- (Step 1) Font file location: `../budhud/resource/fonts/font-latosemibold-original.ttf`
- (Step 3) `CustomFontFiles` clientcheme location: `../budhud/_budhud/resource/clientscheme_fontentries.res`
- (Step 4) `Fonts` clientscheme location: `../budhud/_budhud/resource/clientscheme_lato.res`

# Guide

## Step 1
Download, extract, and then move your font into your HUD's `resource` folder.

Example File Location: `C:/Program Files (x86)/Steam/steamapps/common/Team Fortress 2/tf/custom/my_example_hud/resource`

<kbd>![01 - Download and Move Font](https://user-images.githubusercontent.com/509599/110182293-60230500-7dc1-11eb-9b81-4944f1742ce5.png)</kbd>

## Step 2
Check the font's properties to determine its true name.

- This needs to be checked because a font's internal name may not always match the name of the font file itself

This can be found by opening the font in Windows Font Viewer...

<kbd>![02a - Windows Font Viewer](https://user-images.githubusercontent.com/509599/110182445-9e202900-7dc1-11eb-8eda-16c215f74a18.png)</kbd>

...or by right clicking on the font, going to `Properties`, and then the `Details` tab.
> [!WARNING]
> This method shows the correct value a _large majority_ of the time, but in rare instances it can be incorrect.

<kbd>![02B - Properties - Details](https://user-images.githubusercontent.com/509599/110183131-10ddd400-7dc3-11eb-9c9e-a7c8f0905119.png)</kbd>

## Step 3
Load the font by adding it to the `CustomFontFiles` section of the clientscheme, at the bottom of the file.

Example File Location: `../tf/custom/my_example_hud/resource/clientscheme.res`

<kbd>![03 - Load font in Clientscheme](https://user-images.githubusercontent.com/509599/110183746-68307400-7dc4-11eb-9800-aab7336dd9ec.png)</kbd>

## Step 4
Create a definition for your font by adding it to the `Fonts` section of the clientscheme.

Example File Location: `../tf/custom/my_example_hud/resource/clientscheme.res`

<kbd>![04 - Add font entry to clientscheme](https://user-images.githubusercontent.com/509599/110185227-a75fc480-7dc6-11eb-9d2d-5b979a58cd26.png)</kbd>

## Step 5
Find the element whose font you'd like to change.

- The following hierarchy tree can be used to find element names by using the following console command: `sv_cheats 1; vgui_drawtree 1`
- Drawtree is incredibly useful and and will save your ass, if you're serious about HUD editing you'll want to learn how to use it
- Drawtree will not always point you to the _exact_ file name, so be prepared to use common sense at times (in this example, `HudPlayerHealth` is shownas nested within `HudPlayerStatus`, but the actual `HudPlayerHealth` file is in its own hud file)
- Drawtree and the "Find in Files" command (Notepad++, VSCode, etc etc) is your best friend for tracking down elements

<kbd>![05 - Find the name of the element you want to change](https://user-images.githubusercontent.com/509599/110185599-a1b6ae80-7dc7-11eb-8fea-2ab4e053f353.png)
"Right click > Open image in new tab" to see the full size image</kbd>

## Step 6
Open the file relating to the element you found in step 5, search for the section name, and add your new font definition.

Example File Location: `../tf/custom/my_example_hud/resource/ui/hudplayerhealth.res`

<kbd>![06 - Add your font definition](https://user-images.githubusercontent.com/509599/110186179-4980ac00-7dc9-11eb-9b2d-679eb050ca2f.png)</kbd>