If you have the official screen
--

There is not an elegant solution where one button would work. However, you can add two active lows buttons:

- One to reset/Power on the Pi
- One to power off the Pi

To power on the Pi, solder two pins to the RUN headers right next to the 40-pins row on the board.

To power off the Pi, add any momentary switch button to any pin you like, then add this line to `/boot/config.txt`:

```ini
dtoverlay=gpio-shutdown,gpio_pin=21,active_low=1,gpio_pull=up
```

If you don't have the official screen
--

You can simply make a ON/OFF button for the Pi using GPIO3 Pins.
Keep in mind that this ONLY works for GPIO3.

Instructions:

Open the file `config.txt` in the root folder of the micro sd card.
Write this command to the end of the line:
`dtoverlay=gpio-shutdown`

This command makes GPIO3 to an ON/OFF button.
That just means if you connect a push button to GPIO3 then you get a ON/OFF button.

Use in car:
If you buy a simple 12 volt relay you can make the PI boot/shutdown triggered by ignition.
Same like any car stereo works.

You need to connect the coil of the relay to your switched power line (the line which is powered when ignition is on) and to ground.
The switch contacts of the relay (normally CLOSE) you connect one of it to pin5 and the other to pin6 (GPIO3).

Function:
When you turn on the ignition then the relay gets 12 volt and opens the relay switch.
This will set GPIO3 HIGH and the PI boots.
When you turn the ignition off then the relay closes and GPIO3 is set LOW.The PI shuts down.

Relay:
https://www.amazon.com/Dorman-88069-Universal-Pin-Relay/dp/B00NF0ICSO/ref=sr_1_18?s=automotive&ie=UTF8&qid=1522690265&sr=1-18&keywords=relay+12v+5+pin

Above is a link to Amazon but any other 12 volt/5 pin relay will work!
Relay connectors:

```
pin 85=   SWITCHED power(ignition)
pin 86=   Ground
pin 30=   GPIO pin5
pin 87a=  GPIO pin6
```