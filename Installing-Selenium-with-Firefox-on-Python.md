## Download
### Downloading geckodriver
```
wget https://github.com/mozilla/geckodriver/releases/download/v0.18.0/geckodriver-v0.18.0-arm7hf.tar.gz
tar -xvzf geckodriver*
sudo mv geckodriver /usr/bin
```
> This guide uses `v0.18.0`. For the latest version of `geckodriver`, follow [this link](https://github.com/mozilla/geckodriver/releases/).  

**Note:** I faced some errors with `v0.19.1` that were resolved when I used `v0.18.0` instead. (30 Jan 2018)

## Installing
### Installing Iceweasel
```
sudo apt-get install iceweasel
```

### Installing Selenium
```
# python 2
sudo pip install selenium
# python 3
sudo pip3 install selenium
```