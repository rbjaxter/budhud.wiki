## Description

The default ammo and health text sizes are 40. These can be bumped up to 60 by following the steps below.

## Enabling

1. Navigate to [`\budhud\#customization`](https://github.com/rbjaxter/budhud/tree/master/%23customization)
2. Move [`bh_player_largeammo.res`](https://github.com/rbjaxter/budhud/blob/master/%23customization/bh_player_largeammo.res) and [`bh_player_largehealth.res`](https://github.com/rbjaxter/budhud/blob/master/%23customization/bh_player_largehealth.res) into the `_enabled` folder

## Customizing

If you want to change the fonts more discreetly, you can instead edit the `tall` value for these two entries in `../budhud/fonts/bh_lato.res`: https://github.com/rbjaxter/budhud/blob/master/resource/fonts/bh_lato.res#L60-L84

If you take this approach, you will **NOT** enable the above two customizations (`bh_player_largeammo.res` and `bh_player_largehealth.res`), as these customizations would overwrite your new values.

***