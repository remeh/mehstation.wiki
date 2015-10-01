A clean setup means creating a mehstation database from scratch. You will need to configure each platforms (which are the emulators, the virtual machines, and so on) and each of their executables (which are the roms of the emulators, the images for the virtual machines, etc.)

To do so, a complete configuration tool called `mehstation-config` has been created.

The full list of steps to setup `mehstation`:
  1. Configuring mehstation: the resolution, full screen or not, etc.
  2. Creating a platform in `mehstation-config`
  3. Setting some resources for the platform: a name, an icon, a background to use in the menu, the command to execute,
  4. Adding executables to the platform: for each executable you can fill information such as: the filepath of the executable, a full description, an icon, screenshots, fan arts, a preview video, etc.
  5. Repeat at step 2 for each platform.

#### Step 1 - Configuring mehstation

Simple step, the first thing to do is to edit the `mehstation.conf` file to customize some of the runtime options: the resolution, do you want to have a fullscreen window, the repetition frequency of the input...

#### Step 2 - Creating a platform

In the `mehstation` directory, there is a file called `database.db`.
This file contains all the information to display the platforms, the executables, their images and so on.

A tool called `mehstation-config` has been created to easily edit this file and configuring your assets.

If you were previously using `EmulationStation`, you can import your existing configuration. (See [Import from EmulationStation](https://github.com/remeh/mehstation/wiki/Import-from-EmulationStation))

Creating a platform is easy : launch `mehstation-config` and go to the menu `File > Open` then select your `database.db` to open it.

Your database.db is ready for edition. To create a platform, click on the 'Add platform' button in the bottom left of the window. The name of the platform will be prompted, and when finally provided, the platform will be added.

![Create a new platform.](http://c.remy.io/oijsi67e)

#### Step 3 - Configuring a platform

You can now click on the newly created platform to start editing it.

Two tabs are available on the right:
  * The first tab '*Executables*' is here to configure each executable of the platform.
  * The second tab '*Platform settings*' are a few fields to configure the platform itself.

Directly goes to the second tab to edit the platform settings.

![Platform settings](http://c.remy.io/plt5kyKn)

Fields explanation:
  * Platform name: the name displayed inside `mehstation` for this platform
  * Command: which command should be launched to start this platform. **Important**: an extra parameter `%exec%` must be set to indicate to the launcher where the executable file must be replaced. Ex:
    * `/usr/bin/dosbox %exec`
    * `C:\Emulators\RetroArch.exe -L core.dll %exec%`
  * Icon filepath: the icon which will be displayed for this platform in `mehstation`
  * Background filepath: the background to display when this platform is selected in the `mehstation` platforms list. 

Don't forget to click on the "Save" button to apply the changes.

#### Step 4 - Add executables to the platform

You'll now need to add the executable you want to launch with this platform. Go back to the tab 'Executables' and click on the 'New executable' button. A new executable will be created and selected in the list and you'll have something like this:

![New Executable](http://c.remy.io/VZQEefYP)

##### Basics

Right now, you can start editing the information on the executable in the 'Basics' tab.

Fields explanation:

  * Name: the name that will be displayed inside mehstation
  * Filepath: this is where you direct to the file that the platform will need to execute (it will replace the %exec% flag set in the platform launch command). For example, if the platform is an emulator, the filepath would be the absolute filepath to the ROM to start the emulator with.
  * Genres, Publisher, Developer, Release date, Players, Rating and Description: extra information you can set on this executable, which will be displayed inside mehstation.

This is straight-forward but don't forget to save your changes by clicking on the "Save" button.

##### Resources

After having