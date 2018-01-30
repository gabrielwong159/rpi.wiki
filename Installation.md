There are two main ways to install Raspbian onto your Raspberry Pi.  

## NOOBS
> This is recommended if you are new to working with the Raspberry Pi
#### Download and setup
To get started with NOOBS, first download the image [here](https://www.raspberrypi.org/downloads/noobs/). Personally I use the non-lite version.  

Then, extract all the files inside the downloaded ZIP onto the SD card. The files should not be inside any other subfolder.  

[[https://github.com/gabrielwong159/rpi/blob/master/wiki/images/noobs_installation.png|alt=Sample image of SD card in NOOBS installation]]  

#### Installation
Afterwards, insert the SD card into the Raspberry Pi and boot it up to begin installation. 
NOTE: Plug in the HDMI cable before switching on the Raspberry Pi. For more information, see the page on [HDMI on Raspberry Pi](https://github.com/gabrielwong159/rpi/wiki/Enabling-default-HDMI-on-Raspberry-Pi).

[Official Raspberry Pi documentation on NOOBS installation](https://www.raspberrypi.org/documentation/installation/noobs.md)

## Raspbian
> This installation is preferable as it is lighter - it does not come with GUI and other programs pre-installed
#### Download and setup
To begin, download the `Lite` version of the Raspbian image [here](https://www.raspberrypi.org/downloads/raspbian/).

Then, flash the download image into your SD card. For more information, read and follow the instructions on `Writing an image to the SD card` in the [Raspberry Pi documentation](https://www.raspberrypi.org/documentation/installation/installing-images/README.md).

#### Installation
Insert the SD card into the Raspberry Pi and boot it up. The default credentials are:
```
username: pi
password: raspberry
```
> Please change the default password! Instructions can be found [here](https://github.com/gabrielwong159/rpi/wiki/Changing-your-password).  

Then, follow the instructions in `Part 1 - Build the Foundation` [here](https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=133691) to complete your initial setup.  

At this point, your Raspberry Pi is ready for use. You might find it helpful to [setup SSH](https://github.com/gabrielwong159/rpi/wiki/Setting-up-remote-access#ssh) for headless use. To install a GUI for your Raspberry Pi, continue with the rest of this page.

#### GUI Installation (optional)
Follow the [same link as above](https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=133691), but start at `Part 2 - Bring in the Furniture`.

If you are confused with the instructions, a summary of the commands is shown below. The example shows an installation of RPD, the default GUI that NOOBS comes with.

```
sudo apt-get install --no-install-recommends xserver-xorg
sudo apt-get install --no-install-recommends xinit
sudo apt-get install --no-install-recommends raspberrypi-ui-mods lxterminal gvfs
sudo apt-get install lightdm
startx
```

> If your Raspberry Pi boots up in console mode, type `startx` to start your GUI.