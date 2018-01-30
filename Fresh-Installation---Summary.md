If you have a freshly installed Raspberry Pi, the following steps are a summary on what to do.
```
sudo raspi-config
# set boot options
# set localization options - see below
# enable ssh
# expand filesystem
```
```
sudo apt-get remove libreoffice-*
sudo apt-get remove wolfram-engine
sudo apt-get update
sudo apt-get upgrade
sudo apt-get dist-upgrade
sudo apt-get autoremove
sudo apt-get clean
```

##### Localization options
Here is a more detailed step-by-step guide on changing localization options.

1. Enter `sudo raspi-config` on your terminal
2. Select `Localization Options`
3. Select `Change Locale`
4. Go down to `en.US.UTF-8 UTF-8` and select it with `SPACE`
5. Select `en_US.UTF-8` as the default locale

###### Keyboard Layout
1. Enter `sudo raspi-config` on your terminal
2. Select `Internationalization Options`
3. Select `Keyboard Setup`
4. Your typical keyboard is a 105-key generic US keyboard
5. Use default options for the rest

##### Suggested installations
```
python
python-rpi.gpio
python-dev
python-pip
python3
python3-rpi.gpio
python3-dev
python3-pip
git
vim
nodejs
npm
chromium-browser
xrdp
scons
swig
arduino
```

##### `~/.vimrc`
> For personal bookkeeping
```
set ts=8 sw=4 softtabstop=0 expandtab smarttab backspace=2 number ruler
syntax on
```