Park mode
--
Press the "car snooze" button on the main interface. It will turn the screen off until you connect the phone again. It will drain your battery, so I wouldn't put it in park mode for more than a day or so. In my calculation, it will take about 4 days before the car battery dies if you run a Raspberry Pi with it.

Flip the screen
--
By putting a jumper on GPIO21/Ground (Pin 39-40 - that's the last row of pins), Crankshaft will rotate the screen and reboot. You only need to do this once at boot time, then you can take out the jumper.

Development mode
--
As Crankshaft is designed as a "plug-n-play" solution, it mostly doesn't need to be configured. But if you want to save the settings or change the system, you could do so by [starting it in dev mode](https://github.com/htruong/crankshaft/wiki/Crankshaft-dev-mode).

Turn on the Pi with a button
--
You can shut down the Pi easily with a touchscreen, but how about turning it on after you shut it down? Solder a momentary switch to the RUN header near the GPIO pin row, and you're good to go!

Minimize janking/stuttering
--
I am still unsure what exactly causes the screen to stutter. To minimize the stuttering, don't make it draw maps (switch to any other tab other than maps). This is a high-priority bug and will be investigated seriously.

Customize Crankshaft: Use a wallpaper!
--

[Yes we can!](https://github.com/htruong/crankshaft/wiki/Customizing-Crankshaft)

OK Google
--

**OK Google** works, you need to buy a microphone [like this](https://www.amazon.com/gp/product/B072Q2GH99/) and plug in the USB port of the Pi. The linked microphone is not an affiliated link, it's just a cheap basic microphone that has a long wire and has been verified to work with Crankshaft.

Saving Power
--
If you want to keep the Pi running to avoid reboots during ignition, you can have the Pi and Touchscreen powered separately. By powering the Pi from a constant power source and the screen from the running/ignition source, it will keep the unit running and only restart the touchscreen. However, given that a Pi can take anywhere from 5 to 10 watts (depending on settings such as overclock, fan, WiFi, BTLE...), it is likely you will drain your battery enough to kill it should you not drive it once every few days. Assuming 10 Wh discharge, you're looking at 240 Wh every day and almost 1 kWh every 4 days. Assuming 5 Wh, you're looking at half of those numbers. With a regular 12v 50Ah battery (600 Wh), this will run the Pi for two and a half days (60 hrs) to 5 days (120 hrs) on a single charge. YMMV.