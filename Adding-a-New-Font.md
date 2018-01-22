wip

[<< Table of Contents](https://github.com/rbjaxter/budhud/wiki)


***

## Preface
A video tutorial can be found [here](https://www.youtube.com/watch?v=1k9XE8ncO_U).

🚧 Everything below this is a WIP. The video is a better reference for this type of tutorial. 🚧

## Prerequisites
- A font of your choice (as an example, I'll be using a font called Strawberry Blossom)
- A text editor with good "Replace All" functionality (e.g., Notepad++)

## Installation
1. Extract the font you downloaded

2. Move the TrueType font file (`.ttf` extension) into `\budhud\resource\fonts`.

3. Right click on the font file and go to "Properties" > "Details". Note the name given to the file under "Title". Generally, this Title name is the same as the actual font file, but it varies.

4. Make a copy of the `bh_lato.res` file in the same directory and rename it to whatever you'd like (such as the font name). In my case, I named it `bh_strawberry.res`.

5. Open the newly duplicated file and use the "Replace All" feature to replace `"Lato Semibold"` with whatever the name of your font is.

4. Navigate to `\budhud\resource\clientscheme.res`

5. Under "HUD Font", comment out `#base "fonts/bh_lato.res"` and add a new line for your new font.