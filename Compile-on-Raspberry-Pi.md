It is possible to run `mehstation` on a Raspberry but you'll need to manually compile it. It'l take a lot of times as you'll need to compile some large libraries: `ffmpeg`, `sqlite3`, `SDL2`, `SDL2_image`, `SDL2_ttf`.

# Raspbian

This guide has been redacted using Raspbian Wheezy 2015-05-05.

## Basics

Some basics packages are needed to compile everything:

```
sudo apt-get install build-essential libfreeimage-dev libopenal-dev libpango1.0-dev libsndfile-dev libudev-dev libasound2-dev libjpeg8-dev libtiff5-dev libwebp-dev automake
```

## SDL2

**TODO**

# Sources

This guide has been redacted with help from:
 * https://solarianprogrammer.com/2015/01/22/raspberry-pi-raspbian-getting-started-sdl-2/