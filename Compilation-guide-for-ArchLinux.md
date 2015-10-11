# mehstation

## Dependencies

First, some packages are needed:

```
sudo pacman -S cmake sdl2 sdl2_image sdl2_ttf ffmpeg sqlite3
```

## Compilation

We will clone the mehstation repository:

```
git clone https://github.com/remeh/mehstation
```

Create the compilation files:

```
cd mehstation
cmake .
```

CMake checks for the needed dependencies, so if an error occurred here, ensure to have setup all the dependencies.

Then compile mehstation:

```
make -j4
```

The `mehstation` binary is now available in the current directory.

# mehstation-config

This is an optional step if you've already configured the database.db of `mehstation`.

## Dependencies

```
pacman -S qt5
```

We will get mehstation-config directly from its git repository:

```
git clone https://github.com/remeh/mehstation-config
```

Go inside the directory, create the compilation file and launch the compilation:

```
cd mehstation-config
qmake
make -j4
```

The `mehstation-config` should now be available in the current directory.
