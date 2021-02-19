## Preface
Installation of the hud remains the same regardless of what you intend on using (stream/players hud, etc).

## Video Explanation
A video explaining how to install the HUD can be viewed below:
[![YouTube Video](https://user-images.githubusercontent.com/509599/103961527-80a84900-5109-11eb-9565-7150d26f3058.png)](https://www.youtube.com/watch?v=6I1j5C3bDc8)

_Updated January 1st, 2021_

## Download
Click [this link](https://github.com/rbjaxter/budhud/archive/master.zip) to download the latest version of the hud.

Alternatively, you can navigate to `<> Code` in the navbar above, click `Code`, and then press `Download ZIP`.

## Installation

1. Ensure that you have a `custom` folder in your TF2 directory. The default Team Fortress 2 directory is located in `C:\Program Files (x86)\Steam\steamapps\common\Team Fortress 2\tf\`. If you do not have a `custom` folder in this directory, create one.

2. Extract the hud with your preferred extraction program (I personally use [7zip](http://www.7-zip.org/download.html)).
Once extracted, you should have a folder called `budhud-master`.

3. Move `budhud-master` into your `custom` folder.

Your file directory should now look similar to this picture:

![File Directory](https://user-images.githubusercontent.com/509599/103961934-720e6180-510a-11eb-8b3b-ebda81b90f9b.png)

**IMPORTANT**: The installation path for **any** TF2 HUD is `..\tf\custom\<HUD_NAME>\<HUD_FILES>`.

* Incorrect Install: `..\tf\custom\budhud-master\budhud-master`
* Incorrect Install: `..\tf\custom\_budhud`
* Correct Install: `..\tf\custom\budhud-master`

## Troubleshooting
> **Problem**: I can't find my Team Fortress 2 folder.

**Solution**: Navigate to your Steam library > right click on Team Fortress 2 > Local Files > Browse...

> **Problem**: My game crashes after launch.

**Solution**: Ensure that you moved the entire `budhud-master` folder, _not_ just `_budhud`. 

The `budhud-master` folder should contain the files and folder shown on the [Github Page](https://github.com/rbjaxter/budhud), including `info.vdf`.

> **Problem**: I've installed the hud correctly, but only the menu background is working.

**Solution**: This is likely due to a TF2 update. When there are major TF2 updates, the `ui_version` in `info.vdf` needs to be incremented by 1. If this number does not match the default game's version, the hud will not load.

> **Problem**: I get the following error...

>![50d73e5d29af9927fa099a557fc14917](https://user-images.githubusercontent.com/509599/108314235-6d5bb500-716e-11eb-921a-fd70af1b8eb5.png)

**Solution**: Ensure that all of the hud files & folders (`materials`, `resource`, `scripts`, `info.vdf`, etc) are in `custom\budhud`, NOT just `custom`

> **Problem**: Your hud, along with every other hud I try, does not work.

**Solution**: Check to see if you have multiple TF2 installations. You may have TF2 on another drive, which may be causing issues.

> **Problem**: My problem is not listed here.

**Solution**: Please feel free to post in the [budhud Discord](https://discord.gg/PTWkt3h) and someone will try to help you out!

***