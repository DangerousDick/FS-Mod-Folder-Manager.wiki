# Farming Simulator Mod Folder Manager

## Manage your mods by using separate directories for different maps
(Works with FS19, FS22 and FS25)

This helps to avoid mod conflicts from having multiple maps in your mod folder or mods you don't need for the game you are playing.
It is especially useful if you play multiplayer games as you can install only the mods required for the server.

<img width="380" alt="Application image" src="https://github.com/DangerousDick/FS-Mod-Folder-Manager/wiki/images/application.png" />

This application uses the sub-folders in the "Mod Folders Path" to store the mods you wish to use for the map you are playing.
It updates the attributes in the modsDirectoryOverride tag in the gameSettings.xml file, located in the "Game Folder Path", to use the selected folder when the game is launched.


## Current Override
This is the current data from the gameSettings.xml file it will change when the "Set Mod Override" button is clicked.

## An example
1. I use the folder c:\fs25mods as my top level mods folder.
1. In that folder I create my individual mod folders for the maps I am playing, for example "Riverbend Springs", "Hutan Pantia" and "New Frontier" which are the folders that appear in the list on the left.
1. Selecting one of those folders will populate the list on the right with the mods it contains.
1. Double clicking a folder on the left will launch the game and set the folder as the "Current Override" mod folder to use.

## Update Character Name
Here you can update your character name so you can change it for the game you want to load. Simply click the "Change Name" button then type in the name you wish to use and click "OK" before launching the game.

## Update Savegame Money
**Note: You must exit the game before changing the value**<br>
Need to update your in-game money. Simply select the savegame you wish to update from the dropdown list, then type in the amount and click the "**Set**" button.

## Favourite Mods
I have quite a few mods I really like but don't necessarily want to have in every game so I have also created a folder c:\fs25FavoriteMods which contains sub-folders containing those mods I like to use regularly, for example a folder called Tractors for tractor mods, another called EssentialScripts for those I use in every game such as the def pack and guidance steering. This helps me keep track of the mods I like and makes it easy to create a new mods folder using the menu "Mods Files" -> "[Create New Mods Folder](https://github.com/DangerousDick/FS-Mod-Folder-Manager/wiki/Create-New-Mods-Folder)". You can even create, save and load lists to help you manage your mods.
Note: This feature work locally it does not hook into the ModHub. You will need to keep these files up to date manually but I find the mods I use do not get updated often.
