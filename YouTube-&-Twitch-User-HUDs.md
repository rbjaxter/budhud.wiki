## Description

Some users prefer their HUD to look slightly different from the core HUD, and their versions of the HUD can be found in [`..\budhud\#users\`](https://github.com/rbjaxter/budhud/tree/master/%23users).

## Steps

1. Navigate to [`..\budhud\#users\`](https://github.com/rbjaxter/budhud/tree/master/%23users)
2. Find the name of the person whose HUD you'd like to use and remove the underscore from the end of the name of the folder. For instance, `dane_` would be renamed to `dane`. 

The core HUD must be installed the same either way (see: [HUD Installation](https://github.com/rbjaxter/budhud/wiki/Installation)).

## Additional Note
Generally speaking, I would advise against using someone's `#users` customizations _and_ making your own changes unless you know what you're doing. 

If you attempt to make a change to the hud in `_budhud` but a `#users` customization is already changing that same file and value, your value will not affect the hud. This is because `#users` customizations are designed to be loaded before anything else.

![image](https://user-images.githubusercontent.com/509599/126824574-765f5571-f9b5-4c3c-ab97-5dd71a07dbd8.png)
