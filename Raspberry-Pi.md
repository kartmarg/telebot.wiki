## Raspberry Pi 3
We are using the Raspberry Pi 3 to run most of the code here. We decided to use this Pi version because of it's integrated Wi-Fi and Bluetooth Modules.

## Raspbian Version
We are using Raspbian Jessie with Pixel to develop the app.
* Version: March 2017
* Release date: 2017-03-02
* Kernel version: 4.4
* Release notes:  [Notes](http://downloads.raspberrypi.org/raspbian/release_notes.txt)
* Source: Open-source distributed by Raspberry Pi Organization

## Kivy Installation
We just followed the instructions over at the [Kivy homepage](https://kivy.org/docs/installation/installation-rpi.html) and installed it correctly, after some issues. Write the following into the RPi's terminal after ensuring you have a working internet connection.

```
sudo apt-get update
sudo apt-get install libsdl2-dev libsdl2-image-dev libsdl2-mixer-dev libsdl2-ttf-dev \
   pkg-config libgl1-mesa-dev libgles2-mesa-dev \
   python-setuptools libgstreamer1.0-dev git-core \
   gstreamer1.0-plugins-{bad,base,good,ugly} \
   gstreamer1.0-{omx,alsa} python-dev libmtdev-dev \
   xclip
sudo pip install -I Cython==0.23
sudo apt-get install libgles2-mesa-dev
sudo pip install git+https://github.com/kivy/kivy.git@master
```

Issues:
- Didn't install Kivy correctly so we started everything again following the instructions minutely. We believe the problem was when running ```sudo apt-get update``` the RPi didn't download everything correctly.

##Audio:
```
sudo amixer cset numid=3 1
```