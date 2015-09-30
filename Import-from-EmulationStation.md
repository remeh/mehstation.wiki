# Import from EmulationStation

Setuping the mehstation front-end could be done using an existing install of `EmulationStation`. A tool has been created to convert a  `gamelist.xml` of `EmulationStation` inside the internal database of `mehstation`.

First you need to know that a `gamelist.xml` file of `EmulationStation` is the configuration for *one* emulator and all of its games, their description, extra-information and cover images filepath.

So, to import all the platforms managed by an `EmulationStation` install, the import must be called many times, on the different `gamelist.xml` files.

### Create the platforms in the mehstation database

To start importing a platform, you must first create it in `mehstation-config`. Launch `mehstation-config` and open your mehstation `database.db` file.

**TODO** Load the mehstation database.db file

Then, create the new platform we will import from `EmulationStation`:

![Create a new platform.](http://c.remy.io/oijsi67e)

A prompt will ask you the wanted name for this platform. After having provided a name, the platform will appears in the platforms list.

![Note the assigned number](http://c.remy.io/EdqdqLvf)

Note the appeared number near the platform’s name : it is the internal ID of the platform in mehstation. You’ll need it to import the `gamelist.xml` file into this platform.

### Import the gamelist.xml into the platform configuration