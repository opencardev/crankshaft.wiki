You can simply make a ON/OFF button for the Pi using GPIO3 Pins.
Keep in mind that this ONLY works for GPIO3.

Instructions:

Open the file "config.txt" in the root folder of the micro sd card.
Write this command to the end of the line:
dtoverlay=gpio-shutdown

This command makes GPIO3 to an ON/OFF button.
That just means if you connect a push button to GPIO3 then you get a ON/OFF button.

Use in car:
If you buy a simple 12 volt relay you can make the PI boot/shutdown triggered by ignition.
Same like any car stereo works.

You need to connect the coil of the relay to your switched power line (the line which is powered when ignition is on) and to ground.
The switch contacts of the relay (normally open) you connect one of it to pin5 and the other to pin6 (GPIO3).

Function:
When you turn on the ignition then the relay gets 12 volt and closes the relay switch.
This will set GPIO3 LOW and the PI boots.
When you turn the ignition off then the relay opens and GPIO3 is set HIGH.The PI shuts down.
