[<< Table of Contents](https://github.com/rbjaxter/budhud/wiki#table-of-contents)


***


## Custom Main Menu Background
Prerequisites:
- VTFEdit - [Website](http://nemesis.thewavelength.net/index.php)
- Find a wallpaper that matches your native TF2 resolution (otherwise, it will stretch)

Steps:

1. Open VTFEdit

2. Navigate to File > Import and find your image

3. On the next screen, leave the options to their defaults and hit okay.
![Fig 1](http://i.imgur.com/Ps5Reuq.png)

4. Next, under **Flags:** on the left, ensure that **No Mipmap** and **No level of detail** are checked.
This will ensure that your graphics settings do not affect the quality of the background.
![Fig 2](http://i.imgur.com/Si4Nxbp.png)

5. Navigate to File > Save as and name it **background_upward**. It will then be saved with the .vtf extension, or Valve Texture File.

6. Next, duplicate this file and rename the copy to **background_upward_widescreen**. You should now have two VTF files called **background_upward** and **background_upward_widescreen**. 

7. Navigate to `\budhud\materials\console` and move the two files you created into this directory. If you did this right, it'll ask to overwrite the two files already present in this directory.

8. Finally, navigate to `\budhud\#Customization\_Enabled` and move or delete `bh_MenuGIF.res`.


***


[<< Table of Contents](https://github.com/rbjaxter/budhud/wiki#table-of-contents)