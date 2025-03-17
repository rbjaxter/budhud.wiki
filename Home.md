Welcome to the budhud wiki! Please check the sidebar to the right for help and information regarding the hud.

## Modifying the HUD
For minor changes, whatever your native text editor is should be fine. 

* Windows: [VSCode](https://code.visualstudio.com/download) with Revan's [VSCode VDF](https://marketplace.visualstudio.com/items?itemName=pfwobcke.vscode-vdf)
     * Nothing comes close to these two things combined when it comes to HUD Editing
* Mac: [Sublime](http://www.sublimetext.com/3)

## budhud PowerShell Script
>[!NOTE]
>This is currently only available for Windows PCs due to some of the dependencies used

budhud includes a shell script (budhud Updater.ps1) in the base directory that will allow you to do a few different things:

- Verify that your HUD installation is correct
- Download/update the default HUD files 
- Download/install a fresh version of the HUD from GitHub
- Set your HUD language
- Compile the HUD's #base lines (which can improve performance in certain scenarios)

The source code for the PS script is available here, in case you'd like to take a look over it: https://github.com/rbjaxter/budhud/blob/master/budhud%20Updater.ps1

![budhud Updater](https://github.com/rbjaxter/budhud/assets/509599/59c413a6-59ea-4a1d-b737-1c7a841ef6a9)

To open this file, you need to Right click the file and select Run with PowerShell. 

## Shell Script Troubleshooting
If the script does not work, you may need to change your execution policy. Searching for "execution policy" in Windows should bring you to the correct setting.

<kbd>![NVIDIA_Share_OlE9BXFv8s](https://github.com/rbjaxter/budhud/assets/509599/1a88144c-a00e-4613-8b05-d972c8715c29)</kbd>

<kbd>![ApplicationFrameHost_Jc7Lku9oXW](https://github.com/rbjaxter/budhud/assets/509599/d50be921-d3eb-4e37-a46e-17070e3ea8e8)</kbd>

If you're still having issues, try right clicking the file and going to `Properties`. Then at the bottom of the `General` tab, look for this option:
![image](https://github.com/user-attachments/assets/c42cc222-7532-4ce9-b927-3e23b53f4143)

>[!NOTE]
>This is known as the [Mark of the Web](https://en.wikipedia.org/wiki/Mark_of_the_Web). This is applied by Windows to this file because it's a script file (.ps1) downloaded from the internet.

## Additional Help
If you need more help, feel free to post in the [**Discord**](https://discord.gg/PTWkt3h) and someone will help you out!