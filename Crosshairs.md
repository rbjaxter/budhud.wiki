
⚠️ _The information below pertains to the latest version of the hud. For the older crosshair instructions, see [here](https://github.com/rbjaxter/budhud/wiki/Crosshairs---Pre-31-July-20-Changes)_. ⚠️

## HUD Crosshairs
![Crosshair Image](https://user-images.githubusercontent.com/509599/88011804-1fde7300-cacd-11ea-8560-3a9f2ca73d41.png)

## Enabling
1. Find the crosshair you'd like to use in the image above and make note of the letter/number/symbol that appears **above** it
2. Navigate to [`..\budhud\#customization\_enabled`](https://github.com/rbjaxter/budhud/tree/master/%23customization/_enabled) and open `bh_crosshairs.res`
3. Find the section titled `hud_crosshair_1` and change the letter next to `labeltext` to the letter/number/symbol you found in step 1
4. Set `visible` and `enabled` to 1

If you have the default TF2 crosshair enabled, you'll also have to disable it by using `crosshair 0` in console.

## Crosshair Size & Outline
Crosshair size and outline can be changed by modifying the `font` value. Acceptable size values are any number between 10 and 30.

## Crosshair Color and Damage Flash
Colors for crosshairs are controlled in [`..\budhud\#customization\_enabled\bh_colors.res`](https://github.com/rbjaxter/budhud/blob/master/%23customization/_enabled/bh_colors.res).

## Enabling Multiple Crosshairs
Up to three crosshairs can be added by default. To enable more crosshairs, simply enable `hud_crosshair_2` and/or `hud_crosshair_3` and set the `labeltext` appropriately. These crosshair colors can also be set separately by following the same steps above.

## Crosshair Alignment Issues
If your crosshairs are not centered correctly, you can either:
* In `bh_crosshairs.res`, adjust the `xpos` and `ypos` values
* Increase or decrease the font size

Unfortunately due to the nature of font crosshairs, there will be cases where they cannot be truly centered.

## Crosshair Alternatives
You can use a website such as [cfg.tf](https://cfg.tf/tools/crosshairs/) to generate VTF crosshairs, which will allow you to assign specific crosshairs to specific weapons. I don't provide support for this, but you shouldn't run into any issues using this with the hud.

## Crosshair Credits:
Fog - Fog's Crosshairs

Pete - KnucklesCrosses

Broesel - BroeselHUD Crosshairs

Whayay - yahud Crosshairs

Griever - ToonHud Crosshairs

Seeker - Seekers Crosshair

Huge props to [Hypnotize](https://github.com/Hypnootize/TF2-Hud-Crosshairs) for creating a unified crosshair font!

***