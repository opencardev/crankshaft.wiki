Configuration backup
--

From image 0.2.2, all configurations/customization of Crankshaft is going to be stuffed into boot/crankshaft. So every time you upgrade Crankshaft to a new version, just drag that folder out before you write the image. Then drag it back and overwrite. 

Wallpaper 💖
--

From image 2018-03-09 (alpha 0.1.7) on, to use a wallpaper for the "plug the phone in" screen, simply put a PNG file named `wallpaper.png` (it might be case sensitive, the `.png` is lowercase, be careful) to the `boot` partition and inside the `crankshaft`  folder. If you use Windows, that's the one that shows up on your computer when you plug the SD card in the computer. Just drag the PNG file onto the folder. Enjoy your beautiful car screen :)

The wallpaper should have the dimensions 800px*480px (if you use the official screen), or whatever your screen resolution is.

GPIO triggers
--

You can add GPIO buttons to do really cool things - click here for diagram. You can use physical buttons to adjust the vol control and brightness control and activate OK Google. Note that all the GPIO pins are customizable. You can change it to whatever you want. Vol control by GPIO is enabled by default, but everything else requires you to open the `boot/crankshaft/gpio2kbd.cfg` and uncomment a single line.

Here is one example:

![Pi Frizing](https://user-images.githubusercontent.com/146489/38453100-22f34c9c-3a1e-11e8-9097-194857ad7c08.png)