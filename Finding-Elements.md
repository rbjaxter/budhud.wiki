# Prerequisites
- `sv_cheats 1` enabled server
- Alternatively, you can use this alias in any server: `alias vt "incrementvar vgui_drawtree 0 1 1"`
    - Then, just type `vt` in console and it'll open the drawtree

# Information
`vgui_drawtree` is a very useful tool when you need to find out what an element is (by determining its name in the hud files).

> [!TIP]
> You'll likely be able to find a majority of files you could need to edit by searching through these two links:
> - [Revan - TF2 Resource File List (w/ Images)](https://github.com/cooolbros/tf2-res-file-list)
> - [JarateKing - Master file list](https://github.com/JarateKing/TF2-Hud-Reference/blob/master/2-LISTS/Filelist.md)
> 
> Knowing how to use drawtree is still very helpful.

# Guide

## Step 1
Open drawtree by typing `vgui_drawtree 1` in console (requires `sv_cheats 1` to be set, unless using the alias above)

> [!NOTE]
> _To see the full size of an image in this guide, right click on the image > Open image in new tab_

<kbd>![01a - Console](https://user-images.githubusercontent.com/509599/112548623-be685580-8d79-11eb-882e-acba7caf4fd3.png)</kbd>
<kbd>![01b - vgui_drawtree](https://user-images.githubusercontent.com/509599/112548698-db048d80-8d79-11eb-91f4-cd4e457a2335.png)</kbd>

_Console key is `~` by default_

## Step 2
Check `Highlight Selected` and then go down the tree until you find the element you want to modify highlighted by the red box.

<kbd>![02 - Finding the element](https://user-images.githubusercontent.com/509599/112548765-f8395c00-8d79-11eb-90e8-b2b9c0a000ee.png)</kbd>

It is worth noting that some elements can still be tricky to track down. For instance, `TargetDataLabel` is shown as being under `CMainTargetID`, but the file itself is in `..\resource\ui\targetid.res`. Just be prepared to have to think outside of the box to find the exact element you're trying to edit.

<kbd>![TargetDataLabel Location Example](https://user-images.githubusercontent.com/509599/113493273-c53a4b00-9492-11eb-964f-9b26d407e845.png)</kbd>


## Step 3
Use Notepad++ (or similar program) to search your hud's directory for the element.

_Note that this will only work if the directory you're searching contains all of the default hud's files_

<kbd>![03 - Searching files for element](https://user-images.githubusercontent.com/509599/112548996-59612f80-8d7a-11eb-8807-5b2cc3e36c21.png)</kbd>

## Step 4
Find the file listed in the search results and modify it as needed.

<kbd>![04 - Finding specific file](https://user-images.githubusercontent.com/509599/112549168-988f8080-8d7a-11eb-859c-fecdda1c7b62.png)</kbd>