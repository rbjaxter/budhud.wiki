Welcome to the budhud wiki! Please check the sidebar to the right for help and information regarding the hud.

## Modifying the HUD
If you plan to make changes to the hud, it is best to use a code editor such as either of the two listed below. Otherwise, the code will look like a jumbled mess. Depending on what version of Windows you're on, this may no longer be an issue thanks to Notepad adding support for Unix-style line endings.

* Windows: Notepad++, http://notepad-plus-plus.org/ 
* Mac: Sublime, http://www.sublimetext.com/3

## budhud Updater Script
budhud includes a shell script (budhud Updater.ps1) in the base directory that will allow you to do a few different things:

- Verify that your HUD installation is correct
- Download/update the default HUD files
- Download/install a fresh version of the HUD from GitHub
- Set your HUD language
- Compile the HUD's #base lines (which improves performances in certain scenarios)

To open this file, you need to Right click the file and select Run with PowerShell. 

If this does not work, you may need to run the command `Set-ExecutionPolicy Unrestricted` in a PowerShell window. You can read more about what this does [here](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy), but it basically allows you to run scripts. The full source of the budhud updater script is (of course) also available here in the repo, if you'd like to check it. :)

## Additional Help
If you need more help, feel free to post in the [**Discord**](https://discord.gg/PTWkt3h) and someone will help you out!