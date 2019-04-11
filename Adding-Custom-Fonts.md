[YouTube Tutorial](https://www.youtube.com/watch?v=1k9XE8ncO_U)

## Prerequisites
- A font of your choice downloaded
- Some HUD experience

## Steps
For this example, I'll be adding a font called [Carlito](https://fontlibrary.org/en/font/carlito).

1. Place your font file in `\custom\budhud\resource\fonts`.
2. Right click the font and go to properties. Then, swap over to the `Details` tab and note the `Title`. Since this font is named `Carlito`, this title remains the same. For fonts with longer names, however, this field may change. 
As an example of this, the font file `Lato-Semibold` in the same directory is `Lato Semibold` in the title field.

![Figure 1](http://i.imgur.com/H5pOHpo.png)

3. Navigate to `\custom\budhud\clientscheme.res` and open the file. 
4. At the top, comment out `#base "bh_Lato.res"` and add a new line below it with `#base "bh_Carlito.res"` (in the case of our example).

![Figure ???](http://i.imgur.com/kOXVdTa.png)

5. Add a new entry to the bottom of the list as shown in the image below. For the "name" field, use the name you found in the `Details` tab of the font in step 2.

![Figure 2](http://i.imgur.com/uAFSO31.png)

6. Navigate to `\custom\budhud\resource` and duplicate the file called `bh_Lato.res`. Rename your new file to whatever your font is named. In this case, we'll be renaming ours to `bh_Carlito.res`.
7. Open your new file. Assuming you have Notepad++ installed, hit `CTRL` + `F` on Windows to open up the `Find` window. Next, switch to the `Replace` tab. Under `Find what:`, set it to `"Lato Semibold"`. Under `Replace with:`, set it to the name you found in the `Details` tab of the font in step 2.

![Figure 3](http://i.imgur.com/MCxDf77.png)

The HUD should now work properly with the new font.

## Troubleshooting

> **Problem**: My screen is white!

**Solution**: In your modified clientscheme, verify that there isn't a space between the `#` and `base` in `#base`.
* Correct: `#base "fonts/bh_lato.res"`
* Incorrect: `# base "fonts/bh_lato.res"`

***