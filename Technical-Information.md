This page is where I'll drop any technical information in regards to budhud, so others interested in how the hud works can understand it better.

# Origin
budhud was first started in June of 2014. Like most (if not all) huds at the time, budhud took the default tf2 hud files and made changes to them. While this was nice, it came with the caveat of updates being a _huge_ pain in the ass. Any time there was an update that added/changed/removed code, hud developers would need to find what files changed and make the changes to their hud (a process I absolutely hated). 

At the time, I was also making multiple versions of my hud for my friends to use while streaming (STAR_ hud, truktruk hud, etc). These colloquially became to be known as streamer huds, as they usually hid all names from the hud to prevent stream sniping. What this meant, though, was that any change I made to the main hud had to _also_ be made in the default hud.

Up until August 2016, I had started to dabble with the idea of remaking my hud from scratch, and I had heard of a new way to make huds thanks to [Wiethoofd](https://github.com/Wiethoofd), commonly referred to as `#base`. In layman's terms (read: because I don't know how to properly describe it), `#base` is used to include/reference other files when a hud file is read. 

Wiethoofd utilized this cleverly, by having his hud's files reference the default tf2 hud files. This meant that, whenever there was an update, all he'd have to do is download the default hud files and overwrite his _old_ default hud folder, saving him the headache of having to go through and manually make the changes. I liked this idea a ton, and knowing that it existed is what spurred me to make a new version of my hud.

# Demonstration of #base

Here's an example from my hud:

![Example 1](https://i.imgur.com/UJ4LiX1.png)

When you load into a game, TF2 calls for the `basechat.res` file, located in `\<custom>\resource\ui`. The `#base` lines above tell TF2 to look at those three file paths and load them in ascending order. TF2 will first load `_tf2hud\resource\ui\globalchat.res`, then it will **overwrite** that file with changes made in `_budhud\resource\ui\globalchat.res`, and so on. This means that I can tell TF2 to load the default hud files, _then_ my hud's changes, _then_ any streamer hud changes. This results in me being able to cleanly separate out the different changes I've made to my hud, as well as prioritize the load orders for these files.

The beauty of this is that I learned you could use this to "hide" files until they're needed. For instance, when you first download the hud, the folder called `_stream` is actually called `_stream_`. When the same file check is done in the above example, TF2 can't find the file in `_stream`. This prevents the streamer hud from loading, as the path doesn't technically exist. Knowing this, I also used this method with my hud's customization options to make it possible to simply drag and drop files into a folder called `_enabled`.

![Example 2](https://i.imgur.com/FAgSTLx.png)

Here's a busier example. I want customizations that are made to budhud at the top. Given that HudDev, User Customization, and HUD Customization are disabled by default, it makes sense to have these be called first; if you're enabling customizations, they should overwrite the default settings my hud sets.

# Summary
There are two ways to edit my hud.

## The Easy Way
For when you don't update your hud often. Make changes to files you want to change in the `\_budhud\` directory.

## The Hard Way
If you're a long-time supporter of budhud or YouTuber/Twitch streamer, feel free to reach out to me and I'll add in a `#users` folder for you. This would allow you to keep your customizations even through hud updates.

I would love to do this for everyone, but it's a lot of work. The reason I do this for YouTubers and Twitch streamers is so their audience can quickly get their customizations, but I'm also okay with the idea of doing this for long-time hud users as I know they're going to continue using the hud. If I did it for everyone, there's always the chance I add in changes for someone only to have them stop using my hud.