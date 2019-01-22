The following instructions help you to set up your WiFi connection via the Terminal. You may also opt to do so using the GUI. If so, you can skip this section.

If you are using school WiFi, go straight to [this section](https://github.com/gabrielwong159/rpi/wiki/Setting-up-WiFi-connections/using-school-wifieduroam).

## Setting up WiFi configurations
On your terminal, enter the following command:
```
sudo nano /etc/network/interfaces
```
If you scroll down, you should see a section that looks something like:
```
#allow-hotplug wlan0
#iface wlan0 inet manual
#    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
```

Change the entire section to this:
```
allow-hotplug wlan0
iface wlan0 inet dhcp
wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
iface default inet dhcp
```

When you are done, save and exit. Then move on to the next step.

## Entering WiFi configuration
On your terminal, enter the following command:
```
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
```
At the bottom of the file, add the following section:
```
network={
    ssid="your-network-name"
    psk="your-password"
    key_mgmt=WPA-PSK
}
```

This will allow your Raspberry Pi to connect to the wireless network on start-up. If you have multiple networks, the order of priority will be from top to bottom. You may also set the priority, and the largest priority will be connected first.
```
network={
    ssid="your-network-name"
    psk="your-password"
    key_mgmt=WPA-PSK
    priority=2
}
```

## Setting up Ethernet
For this, you need a LAN cable, and connect your main device to the Raspberry Pi via the LAN port.  

Then, follow the instructions [here](https://anwaarullah.wordpress.com/2013/08/12/sharing-wifi-internet-connection-with-raspberry-pi-through-lanethernet-headless-mode/).

Personally, I have tried and tested `Striner's method`.

## Additional information
### Static IP address
If you require a static IP address, avoid using DHCP. In the `/etc/network/interfaces` file, use the following configuration instead:
```
auto wlan0
allow-hotplug wlan0
iface wlan0 inet static
    address <ip-address>
    netmask <netmask>
    gateway <gateway-address>
    dns-nameservers 8.8.8.8
wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
```

### Using school WiFi/eduroam
For the `/etc/wpa_supplicant/wpa_supplicant.conf` file, use the following configuration instead:
```
network={
	ssid="eduroam"
	proto=RSN
	key_mgmt=WPA-EAP
	pairwise=CCMP
	auth_alg=OPEN
	eap=PEAP
	identity="username@email.com"
	password="your-password-here"
        phase1="peaplabel=0"
	phase2="auth=MSCHAPV2"
}
```

[Source](https://www.raspberrypi.org/forums/viewtopic.php?t=111100)