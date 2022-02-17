1. [Compile the fadecandy server for controlling the LED](https://github.com/scanlime/fadecandy).


Clone it and compile the server part. 

To compile it on recent OSX there is an issue in the makefile. You have to replace two 32 bit flags to 64 flags. 
 
Change the Makefile to:

```
ifeq ($(UNAME), Darwin)
# Mac OS X (64-bit build)
LDFLAGS += -m64
CPPFLAGS += -m64 -DHAVE_POLL_H
```

Start the server:

```./fadecandy/server/fcserver```

2. [Set low latency serial communication](https://github.com/ikaros-project/ikaros/wiki/Set-low-latency-serial-communication)

3. Configure the network device (eyes) that shows up when plugging in Epi. 

Set manual IP on the devices:

LeftEye 

```
192.168.20.1
255.255.255.0
```

RightEye

```
192.168.30.1
255.255.255.0
```

4. To connect to the blue tooth speaker.
Speaker name: X-mini WE

5. [Complie Dynamixel SDK ](https://github.com/ROBOTIS-GIT/DynamixelSDK).

MAC instructions:
```
git clone https://github.com/ROBOTIS-GIT/DynamixelSDK.git
cd DynamixelSDK/c++/build/Mac
make
sudo make install
```
Not tested for other OS (findDynamixel.cmake might need to be updated)
