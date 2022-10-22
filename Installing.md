## MacOS 
### macOS Big Sur (version 11.0)

1. Install [Homebrew The Missing Package Manager for macOS](https://brew.sh)

2. Install dependencies 
```
brew update && brew install cmake libpng jpeg-turbo ffmpeg git git-lfs
```
3. Enable git lfs 
```
git lfs install
```

4. Clone ikaros-project on github 
```
git clone https://github.com/ikaros-project/ikaros.git
```
## Linux
### Ubuntu 18.04 LTS / 20.04 LTS

1. Install dependencies 

```
sudo apt-get update && sudo apt-get install cmake g++ libjpeg-turbo8-dev libgsl0-dev libpng-dev libblas-dev curl libavcodec-dev libavformat-dev libswscale-dev libavdevice-dev git git-lfs -y
```

2. Enable git lfs 
```
git lfs install
```
3. Clone ikaros-project on github 
```
git clone https://github.com/ikaros-project/ikaros.git
```

### Raspberry pi 
See [[Raspberry pi]]


[//]: # "1. Install dependencies "
[//]: # ""
[//]: # "```"
[//]: # "sudo apt-get update && sudo apt-get install cmake g++ libjpeg62-turbo-dev libgsl0-dev libpng-dev libblas-dev curl libavcodec-dev libavformat-dev libswscale-dev libavdevice-dev git git-lfs -y"
[//]: # "```"

[//]: # "2. Enable git lfs "
[//]: # "```"
[//]: # "git lfs install"
[//]: # "```"
[//]: # "3. Clone ikaros-project on github "
[//]: # "```"
[//]: # "git clone https://github.com/ikaros-project/ikaros.git"
[//]: # "```"