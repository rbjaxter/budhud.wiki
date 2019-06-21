This page is where I'll drop any technical information in regards to budhud, so others interested in how the hud works can understand it better.

# Origin
budhud was first started in June of 2014. Like most (if not all) huds at the time, budhud took the default tf2 hud files and made changes to them. While this was nice, it came with the caveat of updates being a _huge_ pain in the ass. Any time there was an update that added/changed/removed code, hud developers would need to find what files changed and make the changes to their hud (a process I absolutely hated). 

At the time, I was also making multiple versions of my hud for my friends to use while streaming (STAR_ hud, truktruk hud, etc). These colloquially became to be known as streamer huds, as they usually hid all names from the hud to prevent stream sniping. What this meant, though, was that any change I made to the main hud had to _also_ be made in the default hud.

Up until August 2016, I had started to dabble with the idea of remaking my hud from scratch, and I had heard of a new way to make huds thanks to [Wiethoofd](https://github.com/Wiethoofd), commonly referred to as `#base`. The Valve developer wiki states that `#base` "reads the file and creates the controls as children of the panel that called the include statement."

Wiethoofd utilized this well by having his hud's files reference the default tf2 hud files. This meant that, whenever there was an update, all he'd have to do is download the default hud files and overwrite his older copy of the default hud folder, and then #base would take care of the rest. This would save him the headache of having to go through and manually make those changes. I liked this idea a ton, and wanted to implement it on a larger scale by building the entire hud off of `#base` includes.

# Demonstration of #base

Here's an example from my hud:

![Example 1](https://i.imgur.com/UJ4LiX1.png)

When you load into a game, one of the files TF2 will attempt to find/load is `basechat.res`, located in `\<custom>\resource\ui`. The `#base` lines above tell TF2 to look at those three file paths and load them in ascending order. TF2 will first load `_tf2hud\resource\ui\globalchat.res`, then it will **overwrite** that file with changes made in `_budhud\resource\ui\globalchat.res`, and so on. This means that I can tell TF2 to load the default hud files, _then_ my hud's changes, _then_ any streamer hud changes. This results in me being able to cleanly separate out the different changes I've made to my hud, as well as prioritize the load orders for these files.

The beauty of this is that I learned you could use this to "hide" files until they're needed. For instance, when you first download the hud, the folder called `_stream` is actually called `_stream_`. When the same file check is done in the above example, TF2 can't find the file in `_stream`. This prevents the streamer hud from loading, as the path doesn't technically exist. Knowing this, I also used this method with my hud's customization options to make it possible to simply drag and drop files into a folder called `_enabled`.

![Example 2](https://i.imgur.com/FAgSTLx.png)

Here's a busier example. Given that HudDev, User Customization, and HUD Customization are disabled by default, it makes sense to have these be the files at the top (or with most priority) first; if you're enabling customizations, they should overwrite anything the default hud would set.