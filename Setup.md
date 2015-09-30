# Setup mehstation

How to setup and configure mehstation.

## Introduction

## Download

## Setup
### 1. Clean setup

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

If you were previously using `EmulationStation`, you can import your existing configuration. (See [Setup - From EmulationStation](https://github.com/remeh/mehstation/wiki/Setup#2-from-emulationstation))

Creating a platform is easy : launch `mehstation-config` and go to the menu `File > Open` then select your `database.db` to open it.

Your database.db is ready for edition. To create a platform, click on the '+' button in the bottom left of the window. The name of the platform will be prompted, and when finally provided, the platform will be added.

![Create a new platform.](http://c.remy.io/tsFJPY7w)

### 2. From EmulationStation

Setuping the mehstation front-end could be done using an existing install of `EmulationStation`. A tool has been created to convert a  `gamelist.xml` of `EmulationStation` inside the internal database of `mehstation`.

First an explanation of a `gamelist.xml` file of `EmulationStation`: it’s the configuration for an emulator of each games, their description, extra-information and cover images filepath.

So, to import all the platforms managed by an `EmulationStation` install, the import must be called many times, on the different `gamelist.xml` files.

### Create the platforms in the mehstation database

To start importing a platform, you must first create it in `mehstation-config`. Launch `mehstation-config` and open your mehstation `database.db` file.

**TODO** Load the mehstation database.db file

Then, create the new platform we will import from `EmulationStation`:

![Create a new platform.](http://c.remy.io/tsFJPY7w)

A prompt will ask you the wanted name for this platform. After having provided a name, the platform will appears in the platforms list.

![Note the assigned number](http://c.remy.io/EdqdqLvf)

Note the appeared number near the platform’s name : it is the internal ID of the platform in mehstation. You’ll need it to import the `gamelist.xml` file into this platform.

### Import the gamelist.xml into the platform configuration

** TODO **