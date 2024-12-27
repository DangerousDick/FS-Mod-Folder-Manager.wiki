# The File Menu
## Open Game Data Directory
This will open the Farming Simulator user data installation folder in Windows File Manager
## Open gameSettings.xml
This will open the Farming Simulator installation gameSetting.xml file in your default XML app
## Open game.xml
This will open the Farming Simulator installation game.xml file in your default XML app
## Refresh Data
This will refresh the data in the lists and the "Current Override" box
## Open Mod Manager Log
Opens the mod manager app log file in your default app
## Open Game Log
Opens the game log file in your default app
## Open Game Notes
Opens a text file containing notes you may have or want to make. Defaults to folder_name.txt e.g. ElmCreek.txt
## Zip Game Data Directory
Creates a zip file of the game data directory. Useful to do before making any changes to your files.
## Exit
Closes the Mods Manager application.

# The Mods Menu
The "Mods" menu allows you to carry actions your mod files and their folders.
## Mod Folder Actions Menu
### Add New Folder
Adds an new folder to the mod folders path, updates the list and selects the new folder.
### Remove Selected Folder
Removes the highlighted folder in the "Mod Folders" list from the mod folders path.  
NOTE: **This action deletes the folder and all of its contents from your PC**  
This can also be done by right clicking a folder in the list.
### Rename Selected Folder
Renames the highlighted folder in the "Mod Folders" to the name given.
### Copy Selected as New Folder
Adds an new folder to the mod folders path and copies the files from the currently selected folder into it. Updates the list and selects the new folder.
## Mod File Actions
### Remove Selected Mod
Removes the highlighted mod file from the folder and removes it from the "Mods List".  
NOTE: **This action deletes the file from your PC**  
This can also be done by right clicking a mod file in the list.
### Copy Mod File(s) to Selected Folder
This will launch the "Open Files" dialog so you can select the file(s) you wish to copy to the currently selected folder
You can select multiple files to copy.
### Copy Mod File(s) to All Folders
This will launch the "Open Files" dialog so you can select the file(s) you wish to copy to **all of your mod folders**
For example, a new mod comes out you want to use in all your games. This will do it for you in a single action.
You can select multiple files to copy.
## Open Mods Folder
Opens the currently selected mod folder in the default file manager e.g. 'Windows File Manager'
## Launch Mod Hub
Launches the default browser to open the "Mod Hub" website
## Create New Mods Folder
Launches the [create new mods folder](https://github.com/DangerousDick/FS-Mod-Folder-Manager/wiki/Create-New-Mods-Folder) dialog allowing you to create a list locally stored mods and create a new folder 


# The Options Menu
This menu allows you to set some options for the application.  
These are checkable menu items, that is, a tick appears next to the menu item when checked.  
![options_menu](https://github.com/DangerousDick/FsModsManager/assets/2580513/45cf40da-1949-461f-9d60-9db70ec0b8b5)

## Mod Options
### Allow Double Click Folder to Launch
If checked then double clicking a mod folder to launch the game is allowed
### Mod Folder Override
If you want to override the games default mod folder this option must be checked.
### Overwrite on Copy
When checked the existing mod files will be overwritten when using any of the copy functions.
### Delete to Recycle Bin
When removing mod file or folder the item will be deleted to the recycle bin not permanently removed.
### Only Show Zip Files
When checked only the .zip files in the mods folder are shown. If Unchecked then all file types in the mods folder will be listed.

## Launch Options
These option allow you to start the game with the console enabled  
**PLEASE MAKE SURE YOU KNOW WHAT THIS MEANS** Google is your friend here search for "Farming Simulator 22 console commands".
### Launch With "In Game Console"
Updates the game.xml file element "Controls" to true if checked. This will allow the "back tick" key to open the console in game.
### Launch With Cheats
This adds the -cheats switch to the launch command which allows the debug/cheat commands to be used in the console.  
Requires "Launch With In Game Console" so will check that menu item as well.
### Launch as Restart
This will add the "-restart" switch when launching the game. This will bypass the intro video and go straight to the menu screen.

## Open User Settings Directory
This opens your local user data directory where the user settings and application log file are located  
**DO NOT** update the settings files manually as this could stop the application from working correctly.

# The Help Menu
## Help
Launches this wiki in your default browser
## About
Displays the application about box 
