Configuration backup
--

From image 0.2.2, all configurations/customization of Crankshaft is going to be stuffed into boot/crankshaft. So every time you upgrade Crankshaft to a new version, just drag that folder out before you write the image. Then drag it back and overwrite. 

Wallpaper 💖
--

From image 2018-03-09 (alpha 0.1.7) on, to use a wallpaper for the "plug the phone in" screen, simply put a PNG file named `wallpaper.png` (it might be case sensitive, the `.png` is lowercase, be careful) to the `boot` partition and inside the `crankshaft`  folder. If you use Windows, that's the one that shows up on your computer when you plug the SD card in the computer. Just drag the PNG file onto the folder. Enjoy your beautiful car screen :)

The wallpaper should have the dimensions 800px*480px (if you use the official screen), or whatever your screen resolution is.

GPIO triggers for Open Auto actions
--

You can add GPIO buttons to do really cool things - click here for diagram. You can use physical buttons to adjust the vol control and brightness control and activate the "OK Google" Assistant. Note that all the GPIO pins are customizable. You can change it to whatever you want. Volume control by GPIO is enabled by default, but everything else requires you to open the `boot/crankshaft/gpio2kbd.cfg` and uncomment a single line.

Here is one example:

![Pi Frizing](https://user-images.githubusercontent.com/146489/39022422-7d5afccc-4403-11e8-98e5-11b60528104a.png)

Example: Map GPIO23 to Next Song
---

You can try looking at the GPIO2kbd config file on boot/crankshaft (just open the SD card with Windows). Rememer to use Sublime text or Notepad++ to open the file. Say you want GPIO23 for NEXT track.

You have to look up what are mappable by looking at this list:

https://github.com/torvalds/linux/blob/master/include/uapi/linux/input-event-codes.h

You see:

https://github.com/torvalds/linux/blob/master/include/uapi/linux/input-event-codes.h#L243

`#define KEY_NEXTSONG 163`

Disregard the 163, it's irrelevant for us. Now, remove the KEY_ in front. NEXTSONG is what we're interested in. Add a line that says:

`NEXTSONG 23`

`GPIO23` should now map to the `NEXTSONG` button. All you have to do now is to boot up Crankshaft, go to OpenAuto settings, go to input and enable the shortcut key for `NEXTSONG`. Save, then you'll be golden.

Currently, OpenAuto has built-in support for those keys:

https://github.com/htruong/openauto/blob/4fa68d1d7c977cccc2c4586b39f893cf9994113a/src/autoapp/UI/SettingsWindow.cpp#L237