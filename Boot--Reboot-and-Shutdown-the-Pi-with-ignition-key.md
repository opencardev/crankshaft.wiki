You can simply make a ON/OFF button for the Pi using GPIO3 AND GPIO27 Pins.


Note:
You Need a 5 pin relay and the shutdown/reboot script.



Instructions:

BOOT:
Gpio3 Wakes up the Pi from halt state by Default (short pin 5 to ground)

Reboot/Shutdown:
download the "reboot/shutdown script from github:https://github.com/scruss/shutdown_button


Use in car:
If you buy a simple 12 volt relay you can make the PI boot/shutdown triggered by ignition.
Same like any car stereo works.

You need to connect the coil of the relay (pin86) to your switched power line (the line which is powered when ignition is on) and (pin85) to ground.
The switch contact 87 of the relay (normally OPEN) you connect to pin 5(GPIO3).
The Switch contact 87a of the relay (normally CLOSE) you connect to pin 13(GPIO27).
The common contact 30 of the relay you connect to pin 6(GROUND)


Function:
When you turn on the ignition then the relay gets 12 volt and closes the relay Switch(87/30).
This will set GPIO3 LOW and the PI boots.
When you turn the ignition off then the relay closes the  Switch contacts(87a/30) and GPIO27 is set LOW.The PI shuts down when ignition is off at least for 5 seconds (TIME is setable in the script)

Relay with wiring harness: https://www.amazon.com/gp/product/B01N66W2XF/

Above is a link to Amazon but any other 12 volt/5 pin relay will work!
Relay connectors:

```
pin 86=   SWITCHED power(ignition)
pin 85=   Chassis Ground (Vehicle electrical system ground)
pin 30=   GPIO Physical Pin 6 or USB ground(Raspberry Pi/USB Ground)
pin 87a=  GPIO Physical Pin 13 (RPI GPIO 27)
pin 87=   GPIO Physical Pin 5 (RPI GPIO 3)
```
**Raspberry Pi GPIO pins:** https://www.raspberrypi.org/documentation/usage/gpio/images/gpio-pins-pi2.jpg

**Raspberry Pi GPIO Pin Numbers:** https://www.raspberrypi.org/documentation/usage/gpio/images/gpio-numbers-pi2.png

**Relay Wiring Pinout:** https://images-na.ssl-images-amazon.com/images/I/71vF%2BJbm5bL._SL1500_.jpg


NOTE:

You can edit the shutdown and reboot times in the script.
Default time for reboot is 2 seconds and default time for shutdown is 5 seconds.
That means if you turn the cars ignition OFF then after 5 seconds the PI will shutdown.
But if you turn ignition off for just 2 seconds and turn ignition ON again then the PI does a reboot.
I would suggest you to set the reboot time to 5 seconds and the shutdown time to 10 seconds.
This way you will have no problems of unwanted reboots when you start the motor of your car(The relay looses power while motor starts).

Have Fun :)
