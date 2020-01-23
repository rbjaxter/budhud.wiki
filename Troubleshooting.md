> **Problem**: My game crashes after launch.

**Solution**: Ensure that you moved the entire `budhud-master` folder, _not_ `_budhud`. 

The `budhud-master` folder should contain the files and folder shown on the [Github Page](https://github.com/rbjaxter/budhud), including `info.vdf`. It will look similar to the image below.

![](https://i.imgur.com/BImF33s.png)

> **Problem**: I've installed the hud correctly, but only the menu background is working.

**Solution**: This is likely due to a TF2 update. When there are major TF2 updates, the `ui_version` in `info.vdf` needs to be incremented by 1. If this number does not match the default game's version, the hud will not load.

> **Problem**: Your hud, along with every other hud I try, does not work.

**Solution:** Check to see if you have multiple TF2 installations. You may have TF2 on another hard drive, which may be causing issues.

> **Problem**: Your hud, along with every other hud I try, does not work (and my Windows files have two blue arrows pointed at each other on the file/folder icons).

**Solution:** The two blue arrows pointing at each other represent Window's file compression function, which is used to save space on Windows. This must be disabled for huds. To do so, do the following:
1. Right-click on `budhud-master` in your custom folder
2. Under the "General" tab, hit "Advanced..."
3. Under "Compress or Encrypt attributes", uncheck "Compress contents to save disk space"