## Zero 2
1. Make sure at least 1Gb is reserved for swap space, otherwise build will fail
1. Always turn on swapspace after boot (otherwise default swap is 100Mb)

1. Install dependencies 

```
sudo apt-get update && sudo apt-get install cmake g++ libjpeg62-turbo-dev libgsl0-dev libpng-dev libblas-dev curl libavcodec-dev libavformat-dev libswscale-dev libavdevice-dev git git-lfs -y"
```
4. Enable git lfs 
```
git lfs install
```
5. Clone ikaros-project on github 
```
git clone https://github.com/ikaros-project/ikaros.git"
```

6. Go to `ikaros/Build` and run `cmake ../`
7. Verify that `libjpeg.so` is found in `/usr/lib/arm-linux-gnueabihf/`
