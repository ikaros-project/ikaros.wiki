(Description:	Ubuntu 18.04.1 LTS)

sudo nano /etc/udev/rules.d/99-low_latency-usb.rules
Add:

`echo ACTION==\"add\", SUBSYSTEM==\"usb-serial\", DRIVER==\"ftdi_sio\", ATTR{latency_timer}=\"1\"`
Save

Reload drivers

`sudo udevadm control --reload-rules`
`sudo udevadm trigger --action=add`

Check the settings:

`cat /sys/bus/usb-serial/devices/ttyUSB0/latency_timer`