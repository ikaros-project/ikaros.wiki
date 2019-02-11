Get serial from device
 
`udevadm info -a -n /dev/ttyUSB1 | grep '{serial}'`

Create rules in 

`sudo nano /etc/udev/rules.d/10-local.rules`

`SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="FTU7EL2U", SYMLINK+="ttyBODY"`
`SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="FTU7LTO5", SYMLINK+="ttyHEAD"`
`SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="FTX14P4R", SYMLINK+="ttyLEFT_ARM"`
`SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="FTU7KTFT", SYMLINK+="ttyRIGHT_ARM"`
`SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="A501EKIZ", SYMLINK+="ttyPUPIL"`

Reload rules
`sudo udevadm control -R`

Reattach devices