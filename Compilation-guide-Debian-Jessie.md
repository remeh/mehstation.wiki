Introduction TODO TODO

# Target

This guide has been redacted using Debian Jessie 8.2.0.

## Basics

Some basics packages are needed to compile everything:

```
sudo apt-get install git cmake build-essential libfreeimage-dev libopenal-dev libpango1.0-dev libsndfile-dev libudev-dev libasound2-dev libjpeg62-turbo-dev libtiff5-dev libwebp-dev automake cmake libsqlite3-dev libavutil-dev libavcodec-dev libavformat-dev git libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev libsdl2-2.0-0 libsdl2-image-2.0-0 libsdl2-ttf-2.0-0 
```

## mehstation

The system is now ready to compile mehstation from its git repository:

```
git clone https://github.com/remeh/mehstation
cd mehstation
cmake .
make
```

The binary `mehstation` will now be ready to use.

## mehstation-config

The configuration tool can also be compiled to run on the Raspberry Pi.

First, install some packages:

```
sudo apt-get install qt5-qmake qtbase5-dev
```

Then, we'll download the latest sources of `mehstation-config` and compile them:

```
git clone https://github.com/remeh/mehstation-config
cd mehstation-config
qmake
make
```

The app can now be started by typing: `./mehstation-config`

# Sources

This guide has been redacted with help from:
 * https://solarianprogrammer.com/2015/01/22/raspberry-pi-raspbian-getting-started-sdl-2/