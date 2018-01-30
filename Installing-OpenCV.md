## Dependencies
First, install several dependencies: 
 
**Compiler**
```
sudo apt-get install build-essential
```
**Required**
```
sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev

# for python 2
sudo apt-get install python-dev python-numpy
# for python3
sudo apt-get install python3-dev python3-numpy
```
**Optional**
```
sudo apt-get install libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev
```

## Download
```
cd ~/Downloads
git clone https://github.com/opencv/opencv.git
```
## Compile
```
cd ~/opencv
mkdir build
cd build
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local ..

make -j4
```
> This process typically takes close to an hour. `-j4` allows it to run in multiple threads. If you encounter errors, run `make` alone.
```
sudo make install
```

## Testing
```
python
>>> import cv2
>>> cv2.__version__
```

## Source
[Link](https://docs.opencv.org/trunk/d7/d9f/tutorial_linux_install.html)
[Alternative source](https://www.pyimagesearch.com/2015/07/27/installing-opencv-3-0-for-both-python-2-7-and-python-3-on-your-raspberry-pi-2/)