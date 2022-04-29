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

```
curl -L https://launchpad.net/artoolkitplus/trunk/2.3.0/+download/ARToolKitPlus-2.3.0.tar.bz2 > ARToolKitPlus-2.3.0.tar.bz2
tar xfv ARToolKitPlus-2.3.0.tar.bz2 
cd {ARToolKitPlus}
cmake .
make
sudo mv include/ARToolKitPlus /usr/local/include
sudo mv lib/libARToolKitPlus.dylib /usr/local/lib/
```