- **Put the car in park mode**: Press the "car snooze" button on the main interface. It will turn the screen off until you connect the phone again. It will drain your battery, so I wouldn't put it in park mode for more than a day or so. In my calculation, it will take about 4 days before the car battery dies if you run a Raspberry Pi with it.

- **Flip the screen**: By putting a jumper on GPIO21/Ground (Pin 39-40 - that's the last row of pins), Crankshaft will rotate the screen and reboot. You only need to do this once, then you can take out the jumper.

- **Development mode**: As Crankshaft is designed as a "plug-n-play" solution, it mostly doesn't need to be configured. But if you want to save the settings or change the system a bit, you could do so by starting it in dev mode. It will not start the head unit app automatically until you ask it to (issue `sudo systemctl start autoapp`). To enable dev mode, put a jumper on GPIO4/Ground (Pin 07-09). Dev mode will be available as a feature starting on image 2018-03-05 on.

- **Turn on the Pi with a button**: You can shut down the Pi easily with a touchscreen, but how about turning it on after you shut it down? Solder a momentary switch to the RUN header near the GPIO pin row, and you're good to go!

- **Minimize janking/stuttering**: I am still unsure what exactly causes the screen to stutter. To minimize the stuttering, don't make it draw maps (switch to any other tab other than maps).

- **OK Google**: OK Google works, buy a microphone [like this](https://www.amazon.com/gp/product/B072Q2GH99/) and plug in the USB port of the Pi.