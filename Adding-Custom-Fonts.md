[YouTube Tutorial](https://youtu.be/aGVDq8qXnwU) - _Updated 4/14/19_

## Prerequisites
- A font of your choice
- Some HUD experience

## Steps
For this example, I'll be adding a font called [Product Sans](https://befonts.com/product-sans-font.html).

1. Place your font file in `\custom\budhud\resource\fonts`.
2. Right click the font and go to properties. Then, swap over to the `Details` tab and note the `Title`. The title may not always exactly match the name of the font, so it's important to check this. 
As an example of this, the font file `Lato-Semibold` is `Lato Semibold` in the title field.

![Figure 1](https://i.imgur.com/pGlC5sv.png)

3. Navigate to `\custom\budhud\clientscheme.res` and open the file. 
4. At the top, comment out `#base "fonts/bh_Lato.res"` and add a new line below it with `#base "bh_product_sans.res"`. This can be named whatever you want; it'll just need to match the name used for the file in Step 6.

![Figure 2](https://i.imgur.com/a4N3XEZ.png)

5. Add a new entry to the bottom of the list as shown in the image below. For the "name" field, use the name you found in the `Details` tab of the font in step 2.

![Figure 3](https://i.imgur.com/zg91ps0.png)

6. Navigate to `\custom\budhud\resource` and duplicate the file called `bh_Lato.res`. Rename your new file to whatever your font is named. In this case, we'll be renaming ours to `bh_product_sans.res`.
7. Open your new file. Assuming you have Notepad++ installed, hit `CTRL` + `F` on Windows to open up the `Find` window. Next, switch to the `Replace` tab. Under `Find what:`, set it to `"Lato Semibold"`. Under `Replace with:`, set it to the name you found in the `Details` tab of the font in step 2.

![Figure 4](https://i.imgur.com/0RnKFNn.png)

The HUD should now work properly with the new font.

## Troubleshooting

> **Problem**: My screen is white!

**Solution**: In your modified clientscheme, verify that there isn't a space between the `#` and `base` in `#base`.
* Correct: `#base "fonts/bh_lato.res"`
* Incorrect: `# base "fonts/bh_lato.res"`

***