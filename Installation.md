[<< Table of Contents](https://github.com/rbjaxter/budhud/wiki)


***


## Preface
Installation of the hud remains the same regardless of what you intend on using (stream/players hud, etc). This installation tutorial is also available in [video form](https://youtu.be/2w91LplQKmg) if you prefer hearing my obnoxious voice describe this process instead. 3/13/2018 note: this is now slightly out of date with the small file structure change, but it may still help.

## Download
Click [this link](https://github.com/rbjaxter/budhud/archive/master.zip) to download the latest version of the hud.

Alternatively, navigate to ![<> Code](https://i.imgur.com/GNHOZz8.png) and then click ![Clone or Download](https://i.imgur.com/urEysfY.png). Then, click ![Download ZIP](https://i.imgur.com/RjOm8ov.png).

## Installation
1. Ensure that you have a `custom` folder in your TF2 directory. The default install directory is `\Program Files (x86)\Steam\steamapps\common\Team Fortress 2\tf\`. If you do not have a `custom` folder in this directory, create one.

2. Extract the hud with your preferred extraction method (I personally use [7zip](http://www.7-zip.org/download.html)).

3. Once extracted, you should have a folder called `budhud-master` that contains the folders `#Customization`, `_budhud`, `_stream`, `_tf2hud`, `cfg`, `materials`, `resource`, and `scripts`. This will also contain `.gitignore` and `README.md`. These two files can be ignored/deleted.

4. Move this folder into your `custom` folder.

Your file directory should now look similar to this picture: 
![Directory Appearance](http://i.imgur.com/2dDKbSl.png)

## Troubleshooting

> **Problem**: My game crashes after launch.

**Solution**: Ensure that you moved `budhud-master`, _not_ `_budhud`.

> **Problem**: I've installed the hud correctly, but only the menu background works.

**Solution**: This is likely due to a TF2 update. When there are major TF2 updates, the `ui_version` in `\budhud\info.vdf` is incremented by 1. This will cause the hud to not load.

## Additional Information
If you're looking to install a customized version of this HUD (such as Dane's), see the instructions [here](https://github.com/rbjaxter/budhud/wiki/Customization#custom-user-huds).

***


[<< Table of Contents](https://github.com/rbjaxter/budhud/wiki)