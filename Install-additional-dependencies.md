## Optionally Install freenect 
Freenect is used by the Ikaros module Kinect.
http://openkinect.org/wiki/Getting_Started#Homebrew

OSX

```brew install libfreenect```

Linux

```sudo apt-get install freenect```

## Optionally Install ARToolKitPlus
ARToolKitPlus is used by the Ikaros module MarkerTracker.
https://launchpad.net/artoolkitplus

To intall a modified version of ARToolKitPlus

```
git clone https://github.com/birgerjohansson/artoolkitplus
cd artoolkitplus
cmake .
make
sudo make install
```