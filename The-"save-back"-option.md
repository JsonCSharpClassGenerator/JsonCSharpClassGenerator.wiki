The purpose of this change was to provide the application with a windows standard menu that can be used to extend the functionality in the program without adding more buttons to the UI. To that end, three top level menus have been provided; File, Json and Help. These encompass the following functionality:

+ **File -> Load Json File** - Gives you the ability to browse to a JSON file on disk and load it in to the edit window ready for editing.
+ **File -> Save Json File** - Saves the current edit window back to disk if you have made changes to it. If you have not previously opened a file (i.e. you just started editing Json), you will be prompted for the name of the file to save. _Ctrl+S_
+ **File -> Save Json As** - Saves the current edit window to disk. You will be prompted for the name of the file you want to create/overwrite.
+ **File -> Close Json File** - Closes the last opened file and clears the edit window.
+ **File -> Exit** - Closes the program. _Alt+F4_
 
+ **Json -> Paste & Go** - Is the same paste/convert functionality provided by the corresponding button. _F9_
+ **Json -> Generate** - Is the same code generation functionality provided by the Generate button. _Alt_G_
+ **Json -> Validate** - Attempts to validate the JSON in the edit window. You will be presented with a diagnostic message if there is a problem with the file or a success message of the file is correctly formatted. _Alt+V_
 
+ **Help -> About** - Displays program version and copyright information. _F1_

