Quick tips for when things go wrong.

# Phone connectivity (USB)

If your phone is not connecting to your Crankshaft head unit via USB (as opposed to WiFi or Bluetooth) a common cause can be the USB cable. Not all USB cables are created equal. Some cables only provide charging capability and do not include the data wires. 

# Display flickering

Some users have reported display brightness flickering with their Official Raspberry Pi touchscreens.

This can be caused when the touchscreen is powered via GPIO due to contact resistance inherent to the GPIO pins and standard connection wires. 

To resolve this problem, you can try:

- upgrading your GPIO wires
- powering your unit via the touchscreen's Micro-USB port instead of the Raspberry Pi's Micro-USB port
- using the Official, 90-degree, Type-A to Micro-USB [Raspberry Pi Touch Screen USB Power Cable](https://www.modmypi.com/raspberry-pi/accessories-198/output-adaptors/adaptors-and-extension-cables/raspberry-pi-official-touch-screen-usb-power-cable)