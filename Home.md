Welcome to the BB Charter Wiki!

This is a modified version of KomDog's official Level Editor that's used to make mods for the release version of Beat Banger. While you may need to add or edit certain files manually, this version aims to add more functions to the editor and look aesthetically consistent with Beat Banger.

This wiki is to explain how to use the charter. If you want to know all the functions of a Beat Banger level, be sure to check out the [Beat Banger Semi-Official Mod Guide](https://docs.google.com/document/d/1Im2zJNyVFpwrV2_12rDXBHwzJ03Wqk0SoVeHJhfXZ0M/). Fair warning that it may be slightly outdated
# Installation
There are compiled builds for Windows, Linux, and macOS which you can find through the official Beat Banger or Beat Banger Creators Discord.

* Windows - bbcharter.exe, bbcharter.console.exe
* Linux - bbcharter.x86_64, bbcharter.sh
* macOS - bbcharter.zip (BB Charter.app, BB Charter.command)

For the macOS version, since the app is unregistered, you’ll need to do the following:
1. Using Finder, locate the BB Charter app (not through Launchpad) to access the shortcut menu.
2. Open the app once if you haven't already.
3. Control-click the app, then choose Open from the shortcut menu.
4. If you want to use the app with the console, control-click the command script and open it.
Now you can use BB Charter like any other app.
# Compilation
You can also compile the builds yourself or run them directly through Godot:
1. Download the latest Godot version for your platform (including dev versions) and install it to your computer
2. Click the green "Code" box and either download as a ZIP, or install GitHub Desktop and select "Open with GitHub Desktop" (the second way is easier for updating with the GitHub source). You can also type `git clone https://github.com/KirbyKid256/BBCharter` via console commands.
3. Open Godot and select "Import" to import the project file of BB Charter.

After this, you can do one of the following:
- Click on the play button to run directly from the project
- Go to the Project tab, select "Quit to Project List" or reopen Godot, click on BB Charter, then click on "Run" to run through Godot
- Select "Export..." and export the build for your OS
# Project Setup
Once you open the charter, you can’t actually do anything until you either create a new project or open an existing project. You can do this by either clicking the "File" tab in the menu bar or pressing Ctrl/Cmd + N for a new project, or Ctrl/Cmd + O to open a project.
## New Project
Selecting "New Project" creates a project in a selected folder or re-adds any missing files if the project folder is invalid/broken. Here, you can easily create an empty folder in a directory of your choosing and it’ll automatically give you six empty config files. Unfortunately until a solution is provided, this can't copy embedded audio files into your file system. So you will need to pick a song before testing your level in-game.
## Open Project
Selecting "Open Project" opens an existing valid project folder of your choice. A valid project means that there aren’t any essential files missing for the game and charter, that the folder you selected is a Level folder, and that all the config files are formatted properly. If the project doesn’t open, you may need to check if you have the right directory, if any of the config files are broken first, or if there are any missing essential files like `asset.cfg`, `notes.cfg`, and `keyframes.cfg`.
# Materials Needed
For many Beat Banger mods, there’s a common set of files and file types you need for a mod. A more in-depth explanation of what you can add to your projects can be found in the Mod Guide.
Before you use the charter, you'll need a few things:
- A program to edit text files (just in case)
- An OGG/MP3 file of the song you want to use
- PNG, JPG/JPEG, or WEBP sprite sheets of the animations you'll be using in your mod
- An OGV for the climax / end of the level

If you don't have these, copying the bin folder from Beat Banger and placing it next to the application will allow you to use FFMPEG and convert any of the formats that are not listed above.