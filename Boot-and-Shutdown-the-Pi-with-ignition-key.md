You can simply make a ON/OFF button for the Pi using GPIO3 Pins.
Keep in mind that this ONLY works for GPIO3.

NOTE:

 
This description makes just the ignition key to a simple ON/Off button BUT it does not stand your cars Motor starts.
That means when you start your cars Motor then the relay looses power for a few seconds and this causes the PI to shut down.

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

Relay with wiring harness: https://www.amazon.com/gp/product/B01N66W2XF/

Above is a link to Amazon but any other 12 volt/5 pin relay will work!
Relay connectors:

```
pin 85=   SWITCHED power(ignition)
pin 86=   Ground
pin 30=   GPIO pin5
pin 87a=  GPIO pin6
```

NOTE:If you notize that your PI restarts automatically a few seconds after it is shuted down then edit config.txt like this:

dtoverlay=gpio-shutdown

dtoverlay=gpio-poweroff

This makes the whole thing bullet proof;)