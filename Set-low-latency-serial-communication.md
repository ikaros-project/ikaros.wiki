### OSX 10.11.6:

Turn off kext security

Reboot in recovery mode (cmd-r).

Run (in terminal):

`csrutil disable`

To check the result
`csrutil status`


Reboot computer

Install FTDI drivers and edit the latency timer.
[FTDI Driver](https://www.ftdichip.com/Drivers/VCP.htm)

Figure out the chipset used by the USB to serial device.

Plug in the device and check the system information. System report -> Hardware -> USB. Convert the product ID and vendor ID in hex to decimal. Find the product ID and Vendor ID in Library/Extensions/FTDIUSBSerialDriver.kext/Contents/Info.plist and add this section 

`sudo pico /Library/Extensions/FTDIUSBSerialDriver.kext/Contents/Info.plist`

```
<key>ConfigData</key>
<dict>
   <key>LatencyTimer</key>
   <integer>1</integer>
   <key>MIDI</key>
   <false/>
</dict>
```

USB2Dynamixel device:

`sudo pico /Library/Extensions/FTDIUSBSerialDriver.kext/Contents/Info.plist`
```
  <key>FTDI R Chip</key>
                <dict>
                        <key>CFBundleIdentifier</key>
                        <string>com.FTDI.driver.FTDIUSBSerialDriver</string>
                        <key>ConfigData</key>
                        <dict>
                                <key>LatencyTimer</key>
                                <integer>1</integer>
                                <key>MIDI</key>
                                <false/>
                        </dict>
                        <key>IOClass</key>
                        <string>FTDIUSBSerialDriver</string>
                        <key>IOProviderClass</key>
                        <string>IOUSBInterface</string>
                        <key>bConfigurationValue</key>
                        <integer>1</integer>
                        <key>bInterfaceNumber</key>
                        <integer>0</integer>
                        <key>bcdDevice</key>
                        <integer>1536</integer>
                        <key>idProduct</key>
                        <integer>24577</integer>
                        <key>idVendor</key>
                        <integer>1027</integer>
                </dict>

```
FTDI USB-RS485 Cable:
```
<key>FTDI2XXBM</key>
...
   <key>idProduct</key>
   <integer>24577</integer>
   <key>idVendor</key>
   <integer>1027</integer>
</dict>
```

Dynamixel U2D2 device:
```
<key>FT232H</key>
...
  <key>idProduct</key>
  <integer>24596</integer>
  <key>idVendor</key>
  <integer>1027</integer>
</dict>
```

`sudo touch /Library/Extensions/FTDIUSBSerialDriver.kext/`

`sudo touch /Library/Extensions`

Reboot



### Ubuntu 18.04.1 LTS:

`sudo nano /etc/udev/rules.d/99-low_latency-usb.rules`

Add:

`ACTION=="add", SUBSYSTEM=="usb-serial", DRIVER=="ftdi_sio", ATTR{latency_timer}="1"`
Save

Reload drivers

`sudo udevadm control --reload-rules`

`sudo udevadm trigger --action=add`

Check the settings:

`cat /sys/bus/usb-serial/devices/ttyUSB0/latency_timer`