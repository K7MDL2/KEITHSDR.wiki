Using Visual Studio Code is a very big improvement over the default Arduino IDE.  SO many features to make coding more productive and enjoyable.  Will list them some other time. 

VS Code with the Arduino extension uses the command line access to the supplied compiler and Arduino environment the same way the Arduino IDE does.  This means it knows nothing about the Teensy CPU models since TeensyDuino plugs into Arduino IDE, not VSS Code to bridge the IDE to the Teensy hardware specifics.

To work around this a project called Visual Teensy was developed and is found at https://github.com/luni64/VisualTeensy.

The Verify and Upload buttons in the VS Code Arduino extension will not function but VS Code "tasks" are used to build, clean, upload and debug with menu and keyboard shortcut access.  usually "Control-Shift-B" is made to launch a build and upload.  Visual teensy will use either the Teensy.exe you are sued to seeing with Arduino IDE to upload or can use TyCommander which adds several features including a serial monitor, reset and upload buttons, and can see multiple Teensies.

Using Visual Teensy with VS Code does not change your Arduino IDE and you can use either to build with at any time.  It does have a dedicated subfolder called .vsteensy with build files, settings and cached files used for the build.  In the .vcsode folder are VS code settings files where the tasks are defined and other settings like search paths.  In the main project folder (same as your .ino file) will be a file called  "makefile".  This is used by  VSTeensy from either the command line or from the VS Code and has your .ino file name and a couple pathnames that must be changed to match your current working folder if you ever move/copy it.  By default when first setting up VSTeensy it plugs in full pathnames.  Over time I have made these entries generic and used relative pathnames or environment variables where possible.  Now I just copy the makefile and the .vsteensy/setting.json file to a new project (sketch) folder and edit the makefile .ino filename at the top.  The rest stays the same.  I have the vsteensy build and cache folder moved out of the current folder to keep it cleaner for easier source control and sync with GitHub, no build folder trash to filter out.  

Extensions loaded in VS Code: (TODO - create detailed list)
C/C++
C/C++ extension pack
Ardiuno
Various GitHub extensions
Several Arduino C/C++ Intellisense helpers.



