This page is where I'll drop any technical information in regards to budhud, so others interested in how the hud works can understand it better. I'll be honest, though: I suck at explaining things. Like a lot. sorry

# Origin
budhud was first started in June of 2014. Like most (if not all) huds at the time, budhud took the default tf2 hud files and made changes to them. While this was nice, it came with the caveat of updates being a _huge_ pain in the ass. Any time there was an update that added/changed/removed code, hud developers would need to find what files changed and make the changes to their hud (a process I absolutely hated). 

At the time, I was also making multiple versions of my hud for my friends to use while streaming (STAR_ hud, truktruk hud, etc). These colloquially became to be known as streamer huds, as they usually hid all names from the hud to prevent stream sniping. What this meant, though, was that any change I made to the main hud had to _also_ be made in the default hud.

Up until August 2016, I had started to dabble with the idea of remaking my hud from scratch, and I had heard of a new way to make huds thanks to [Wiethoofd](https://github.com/Wiethoofd), commonly referred to as `#base`. The Valve developer wiki states that `#base` "reads the file and creates the controls as children of the panel that called the include statement." 

In simpler terms, one file acts as the "parent" that contains all of the information needed for the file to work. In my case, this would be all of TF2's default hud files. From there, every `#base` line above it is effectively a "child" of the file below it. Since a "child" file references the parent file, it doesn't need all of the same information within it-- only what you want to change from the parent file. This is also why a lot of my hud files look strange from other hud's files; anything that isn't changing from the default hud file, I remove in the customization file.

Wiethoofd used `#base` very well by having his hud's files reference the default tf2 hud files. This meant that, whenever there was an update, all he'd have to do is download the default hud files and overwrite his older copy of the default hud folder, and then #base would take care of the rest. This would save him the headache of having to go through and manually make those changes. I liked this idea a ton, and wanted to implement it on a larger scale by building the entire hud off of `#base` includes.

# Demonstration of #base

Here's an example from my hud:

![Example 1](https://i.imgur.com/UJ4LiX1.png)

When you load into a game, one of the files TF2 will attempt to find/load is `basechat.res`, located in `\<custom>\resource\ui`. The `#base` lines above tell TF2 to look at those three file paths and load them in ascending order. TF2 will first load `_tf2hud\resource\ui\globalchat.res`, then it will **overwrite** that file with changes made in `_budhud\resource\ui\globalchat.res`, and so on. This means that I can tell TF2 to load the default hud files, _then_ my hud's changes, _then_ any streamer hud changes. This results in me being able to cleanly separate out the different changes I've made to my hud, as well as prioritize the load orders for these files.

One of the fascinating things I discovered with my tests was that you could use this to "hide" files until they're needed. When you first download the hud, the folder called `_stream` is actually called `_stream_`. When the same file check is done in the above example, TF2 can't find the file in `_stream` and skips over it. Applying this to my customization options, this made it possible to simply drag and drop files into a folder to enable them. 

![Example 2](https://i.imgur.com/FAgSTLx.png)

Here's a more involved example. Given that HudDev, User Customization, and HUD Customization are disabled by default, it makes sense to have these be the files at the top (or with most priority) first; if you're enabling customizations, they should overwrite anything the default hud would set.