By default, when the Raspberry Pi boots up and does not detect a HDMI output, it switches to DVI mode.

To allow the Raspberry Pi to always be on HDMI mode by default, go to the `boot/config.txt` file.  
There are two ways of doing this.  
1. Connect the SD card to your computer. You should be able to read the `boot` partition. Open up the `config.txt` file.
2. Boot up your Raspberry Pi. Edit it using `sudo nano /boot/config.txt`.

Once you have gained access to the `config.txt` file, find the line that says:
```
#hdmi_force_hotplug=1
```

Remove the `#` and save the file.

[Source](https://raspberrypi.stackexchange.com/questions/2169/how-do-i-force-the-raspberry-pi-to-turn-on-hdmi)