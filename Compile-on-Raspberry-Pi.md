It is possible to run `mehstation` on a Raspberry but you'll need to manually compile it. It'l take a lot of times as you'll need to compile some large libraries: `ffmpeg`, `sqlite3`, `SDL2`, `SDL2_image`, `SDL2_ttf`.

# Raspbian

This guide has been redacted using Raspbian Wheezy 2015-05-05 on Raspberry Pi model B.

## Basics

Some basics packages are needed to compile everything:

```
sudo apt-get install build-essential libfreeimage-dev libopenal-dev libpango1.0-dev libsndfile-dev libudev-dev libasound2-dev libjpeg8-dev libtiff5-dev libwebp-dev automake
```

## SDL2

Download the latest release of SDL2 and open it. As the time of writing:

```
curl https://www.libsdl.org/release/SDL2-2.0.3.tar.gz -o SDL2-2.0.3.tar.gz
tar xf SDL2-2.0.3.tar.gz
cd SDL2-2.0.3
```

Start `configure` ensuring to use the OpenGL ES backend. This way, we can start `mehstation` without having an X11 instance running.

```
../configure --disable-pulseaudio --disable-esd --disable-video-mir --disable-video-wayland --disable-video-x11 --disable-video-opengl
make
sudo make install
```

## SDL2_image

**TODO**

## SDL2_ttf

**TODO**

## SQLite3

**TODO**

## ffmpeg

This will be the longest thing to compile. **TODO**

# Sources

This guide has been redacted with help from:
 * https://solarianprogrammer.com/2015/01/22/raspberry-pi-raspbian-getting-started-sdl-2/