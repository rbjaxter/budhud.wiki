## Preface
Installation of the hud remains the same regardless of what you intend on using (stream/players hud, etc). This installation tutorial is also available in [video form](https://youtu.be/2w91LplQKmg) if you prefer hearing my obnoxious voice describe this process instead.

## Download
Click [this link](https://github.com/rbjaxter/budhud/archive/master.zip) to download the latest version of the hud.

Alternatively, you can navigate to `<> Code` in the navbar above and then click `Clone or Download`. Then, hit `Download ZIP`.

## Installation

1. Ensure that you have a `custom` folder in your TF2 directory. The default install directory is `\Program Files (x86)\Steam\steamapps\common\Team Fortress 2\tf\`. If you do not have a `custom` folder in this directory, create one.

2. Extract the hud with your preferred extraction program (I personally use [7zip](http://www.7-zip.org/download.html)).

3. Once extracted, you should have a folder called `budhud-master` that contains the folders `#Customization`, `_budhud`, `_stream`, `_tf2hud`, `cfg`, `materials`, `resource`, and `scripts`. This will also contain `.gitignore` and `README.md`. These two files can be ignored/deleted.

4. Move `budhud-master` into your `custom` folder.

Your file directory should now look similar to this picture: 
![Directory Appearance](http://i.imgur.com/2dDKbSl.png)

## Troubleshooting

> **Problem**: My game crashes after launch.

**Solution**: Ensure that you moved `budhud-master`, _not_ `_budhud`.

> **Problem**: I've installed the hud correctly, but only the menu background works.

**Solution**: This is likely due to a TF2 update. When there are major TF2 updates, the `ui_version` in `\budhud\info.vdf` needs to be incremented by 1. If this number does not match the default game's version, the hud will not load.

> **Problem**: Your hud, along with every other hud I try, does not work.

**Solution:** Check to see if you have multiple TF2 installations. You may have TF2 on another hard drive, which may be causing issues.

## Additional Information
If you're looking to install a customized version of this HUD (such as Dane's), see the instructions [here](https://github.com/rbjaxter/budhud/wiki/YouTube-&-Twitch-User-HUDs).

***