1. Compile the fadecandy server for controlling the LED. You can find it on github.
https://github.com/scanlime/fadecandy/server

Clone it and compile the server part. To compile it on OS X there is a bug in the makefile. You have to replace two 32 bit flags to 64 flags. 
 
Change the Makefile to:

```
ifeq ($(UNAME), Darwin)
# Mac OS X (64-bit build)
LDFLAGS += -m64
CPPFLAGS += -m64 -DHAVE_POLL_H
```
2. Install FTDI drivers (USB to serial communication) and reduce the latency setting to 1 ms. 

3. Configure the network device that shows up when plugging in Epi. 

Set manual IP on the devices: 
```
192.168.20.1
255.255.255.0
```
And 
```
192.168.30.1
255.255.255.0
```