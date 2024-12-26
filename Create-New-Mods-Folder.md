# Create New Mods Folder

If, like me, you have a lot of favorites mods and keep them in folders such as one for buildings, another for vehicles etc... then creating a mods folder can be a pain and take time. So I have added a menu option to make creating a new mods folder easier.
<br>(**Please note:** I cannot add hooks to the Modub so you must store your favorite mods on your PC)
 
Under the "mods Files" menu click "Create New Mods Folder"

![fs22_create_new_folder_menu](https://github.com/DangerousDick/FsModsManager/assets/2580513/29619ab3-907a-4556-8615-8c3de769b762)

The "Create New Mods Folder" dialog will open containing 3 lists and and some buttons to create your mods folder and list
 *  The first list contains the mod folders
 *  The second list contains the mod files in the selected mods folder
 *  The third list contains the mods files you have selected (initially empty) 

<img width="573" alt="fs22_create_new_folder_dlg" src="https://github.com/DangerousDick/FsModsManager/assets/2580513/b380deef-268e-4e12-8aa0-1b31315b8e13">

If like me your favorites folder(s) are in a different location then click the "Browse" button for the "Default Favorites" folder to set it to your favorites folder location. For example my favorites folders are located at c:\fs22favouriteMods
 * The "Current Favorites" path is the location that populates the "Favorites Folders" list
 * The "Default Favorites" path is the location that is set as the "Current Favorites" path when the form initially loads.
 * The "Saved Lists Path" is where your saved lists are located.
 * The "Selected Mods Files" list is persistent so you can change the "Current Favorites" location as many times as you like and continue adding to the list.
   * For example, change it to your Downloads directory if you have downloaded any new mods you would like to add to the list you are creating.
 1. Clicking a folder in the "Favorites Folders" list on the left shows its content in the "Mod Files" list in the middle.
 1. To add a mod file to the "Selected Mods Files" list simply double click it or right click to "Select All Mods" in the folder
 1. To remove a file from the "Selected Mods Files" list simply double click it or right click to "Remove All" if you want to start again
 1. Once your list is complete and your ready to create the folder click the "Create Mods Folder" button. This will open the "Folder Browse" dialog so you can navigate to or create the folder for the map/game you wish to create
    1. Note: To create a new folder you will need to right click in the right hand pane of the "Folder Browse" dialog and select "New -> Folder" from the context menu
 * If you want to copy a the content of an existing mods folder click the "Create List From Folder" button, navigate to the folder and select it. this populates the list with the folders content
   * Note: This will clear the current list and add the content of the mod folder
   * I have made the choice to search the "Default Favorites" path for the mods and use that path to add to the list. If not found then the path for the copied folder is used. This makes it easy to spot any mods you might want to remove from the list, such as the map and its required mods

### What next
 * The dialog will stay open so you can, if you like, create another folder with the same list of mods, for example if you want to review some new maps
 * Once your list is finished you can if you want to, save it as a text file to be reloaded later, for example "my_must_have_mods.txt"
 * Click the "Load List" button to reload a list.
   * Note: When you load a list you will be asked if you want to clear the current list. Selecting "No" will append mods to your current list allowing you to load multiple saved lists into the "Selected Mod Files" list
 * To clear the "Selected Mods Files" list right click and select "Remove All"
 * To close the dialog click the "Close" button
   * Note: when closing the dialog the "Selected Mod Files" list will be lost so save the list first if you wish to keep it
 
That's it, a simple way to create a mods folder with your favorite mods