# Setup mehstation
How to setup and configure mehstation

## Introduction

**TODO**

## Setup
### 1. Clean setup

### 2. From EmulationStation

Setuping the mehstation front-end could be done using an existing install of `EmulationStation`. A tool has been created to convert a  `gamelist.xml` of `EmulationStation` inside the internal database of `mehstation`.

First an explanation of a `gamelist.xml` file of `EmulationStation`: it’s the configuration for an emulator of each games, their description, extra-information and cover images filepath.

So, to import all the platforms managed by an `EmulationStation` install, the import must be called many times, on the different `gamelist.xml` files.

### Create the platforms in the mehstation database

To start importing a platform, you must start by creating it in `mehstation-config`. First, start by launching `mehstation-config` and opening your mehstation `database.db` file.

**TODO** Load the mehstation database.db file


Then, creates the new platform we’ll import from `EmulationStation`:

![Create a new platform.](http://c.remy.io/tsFJPY7w)

A prompt will ask you the wanted name for this platform. After having provided a name, the platform will appears in the platforms list.

![Note the assigned number](http://c.remy.io/EdqdqLvf)

Note the number appeared near to the platform’s name : it is the internal ID of the platform in mehstation. You’ll need it to import the `gamelist.xml` file into this platform.

### Import the gamelist.xml into the platform configuration

** TODO **