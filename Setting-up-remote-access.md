Setting up SSH allows you to gain remote access to your Raspberry Pi. This is helpful for controlling your Raspberry Pi wirelessly, and without HDMI or other peripherals. Note that both devices need to be on the same network in order for any of these to work.

> To determine your Raspberry Pi's IP address, enter `ifconfig` or `ifconfig wlan0` in the Terminal.
> `wlan0` is your WiFi interface, while `eth0` is your LAN interface.

## SSH
Follow the instructions from `2. Enable SSH` or `3. Enable SSH on a headless Raspberry Pi (add file to SD card on another machine)` on the [Raspberry Pi documentation](https://www.raspberrypi.org/documentation/remote-access/ssh/).

For Windows users, you may use [Putty](https://www.putty.org/) to SSH.

## Remote Desktop Connection
> These instructions are for Windows users
Run the following commands in your Raspberry Pi terminal:
```
sudo apt-get install -y tightvncserver
sudo apt-get install -y xrdp
```

On your Windows machine, open up `Remote Desktop Connection`.