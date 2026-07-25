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
Latest instructions for [installing on Linux](https://github.com/ikaros-project/ikaros/blob/master/docs/LINUX.md)
```
## Linux

 [Homebrew The Missing Package Manager for macOS](https://brew.sh)

Ikaros can be built on recent Ubuntu, Debian, Fedora, and Arch Linux systems. It requires:

- CMake 3.16 or newer
- A compiler with C++20 support
- GCC 10 or newer, or Clang 10 or newer
- BLAS and LAPACK
- libcurl development files
- libjpeg development files
- POSIX thread support

Package names differ between Linux distributions.

### Ubuntu and Debian

These instructions cover Ubuntu 22.04, Ubuntu 24.04, and recent Debian releases.

#### Install required dependencies

```bash
sudo apt-get update
sudo apt-get install -y \
  build-essential \
  cmake \
  git \
  git-lfs \
  libjpeg-dev \
  libblas-dev \
  liblapack-dev \
  libcurl4-openssl-dev
```

#### Install optional image codecs

PNG, TIFF, and WebP support are enabled automatically when their development libraries are available:

```bash
sudo apt-get install -y \
  libpng-dev \
  libtiff-dev \
  libwebp-dev
```

#### Install optional video support

The video modules require the FFmpeg development libraries:

```bash
sudo apt-get install -y \
  libavcodec-dev \
  libavformat-dev \
  libavutil-dev \
  libswscale-dev \
  libswresample-dev \
  libavdevice-dev
```

If these libraries are unavailable, the FFmpeg-dependent modules are omitted from the build.

### Fedora

#### Install required dependencies

```bash
sudo dnf install -y \
  gcc-c++ \
  cmake \
  git \
  git-lfs \
  libjpeg-turbo-devel \
  blas-devel \
  lapack-devel \
  libcurl-devel
```

#### Install optional image codecs

```bash
sudo dnf install -y \
  libpng-devel \
  libtiff-devel \
  libwebp-devel
```

FFmpeg development packages may require enabling an additional multimedia repository, depending on the Fedora release. If FFmpeg is unavailable, the FFmpeg-dependent modules are omitted.

### Arch Linux

#### Install required dependencies

```bash
sudo pacman -S --needed \
  base-devel \
  cmake \
  git \
  git-lfs \
  libjpeg-turbo \
  blas \
  lapack \
  curl
```

#### Install optional image and video support

```bash
sudo pacman -S --needed \
  libpng \
  libtiff \
  libwebp \
  ffmpeg
```

### Clone Ikaros

Enable Git LFS:

```bash
git lfs install
```

Clone the repository:

```bash
git clone https://github.com/ikaros-project/ikaros.git
cd ikaros
```

### Compile Ikaros

Configure and compile a Release build:

```bash
cmake -S . -B Build -DCMAKE_BUILD_TYPE=Release
cmake --build Build --parallel
```

To create a Debug build instead:

```bash
cmake -S . -B Build -DCMAKE_BUILD_TYPE=Debug
cmake --build Build --parallel
```

The resulting executable is:

```text
Bin/ikaros
```

Verify the build:

```bash
./Bin/ikaros -h
```

### Optional dependencies

Some hardware and vision modules require additional libraries. CMake omits most optional modules when their dependencies are unavailable.

Common optional dependencies include:

- FFmpeg for video input and streaming
- Dlib for face detection and recognition
- libusb for USB hardware such as FadeCandy
- Dynamixel SDK for Dynamixel-based robot modules

For Ubuntu and Debian, common optional development packages include:

```bash
sudo apt-get install -y \
  libusb-1.0-0-dev \
  libdlib-dev
```

The Dynamixel SDK must be installed separately.

### Platform limitations

The following modules depend on Apple frameworks and are not built on Linux:

- `AudioInput`
- `AudioOutput`
- Apple CoreMIDI input and output modules
- `AppleVisionFaceDetector`

Audio-processing modules that do not depend on Apple AudioToolbox can still be built.

### Compiler selection

GCC is normally selected automatically. To select it explicitly:

```bash
cmake -S . -B Build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_COMPILER=gcc \
  -DCMAKE_CXX_COMPILER=g++
```

To build with Clang:

```bash
cmake -S . -B Build-clang \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_COMPILER=clang \
  -DCMAKE_CXX_COMPILER=clang++
cmake --build Build-clang --parallel
```

### Running Ikaros

Run a model:

```bash
./Bin/ikaros path/to/model.ikg
```

Run in batch mode for a limited number of ticks:

```bash
./Bin/ikaros -b -s 500 path/to/model.ikg
```

Start Ikaros and open the WebUI at:

```text
http://localhost:8000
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