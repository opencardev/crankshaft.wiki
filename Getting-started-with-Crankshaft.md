This article (15 mins read) will guide you through the basic idea of Crankshaft, the hardware you need to purchase, how to set it up, and some safety tips.

If you'd rather follow a video tutorial: [English](https://www.youtube.com/watch?v=Q9gHsR4foLM), [German](https://www.youtube.com/watch?v=ybhn-rSUr-0). 


Android Auto in a nutshell
--

What is an Android Auto head unit, and what does it do? In a nutshell, an Android Auto head unit is just a glorified projector for your phone. 

The head unit does not run apps by itself, it just projects the video/audio and whatever the Android Auto app tells it to. By in large, the head unit has very little control over what the phone wants to do or what apps are running on it. 

There are two things the Android Auto phone app sends to the head unit: 1, Video 2, Audio. There is one thing the head unit sends back: Touches (and maybe potentially sensory data). 

In a limited sense, the head unit can refuse to help the phone take over the audio, so the head unit can just be a dumb video projector. [It is especially helpful](https://github.com/htruong/crankshaft/wiki/Using-your-Bluetooth-stereo) in cases when you already have a Bluetooth stereo system working the way you like in your car.


You need to make absolutely sure your safety does not depend on its reliability.
--

This is not an official product. Crankshaft and OpenAuto are DIY/development products and are not endorsed or certified by Google. It can break any moment, it can break without warning, and it can stop working with Google's updates should Google decide to do so. Please be advised that although we strive for a quality product that we love to use ourselves, ***this product comes with absolutely no warranty whatsoever**.

Crankshaft is generally a one-man job. OpenAuto is another man's one-man job. I publish this software and guide with the hope that it will be useful and fun to you, with the hope that you do your job of being responsible for your safety.

If you understand that, please proceed. You'll be guided through 3 steps:

1. Buy the hardware
2. Assemble the touchscreen to the Raspberry Pi computer
3. Write Crankshaft to a SD card
4. Put the SD card to the Pi, power it up, run.

Hardware you'll need
--

You'll need the following

![Getting started materials](https://user-images.githubusercontent.com/146489/37870552-e20619ca-2fa6-11e8-8590-584724c83a6c.jpg)


1. Raspberry Pi 2B/3B/3B+: 3B/B+ has built-in WLAN and Bluetooth (might be useful in the future). You can use pretty much any Raspberry Pi except for the Pi 0 which doesn't have the DSI connector.
1. A microSD card that is 4GB or larger. Samsung branded ones (the EVO line) and Sandisk ones are great.
1. [Raspberry Pi Touchscreen](https://www.amazon.com/Raspberry-Pi-7-Touchscreen-Display/dp/B0153R2A9I/): The original 7" works great and no additional power connection required.
1. A smartphone running Android 5.0 (Lollipop) or newer version. Install [Android Auto Gearhead](https://play.google.com/store/apps/details?id=com.google.android.projection.gearhead)
1. USB cable to connect the phone to Pi. 
1. Cigarette lighter to USB converter. Get a proper one with high amperage (2 Amp or more). Don't buy the cheap ones at the dollar stores.
1. USB cable to micro USB to power the Pi.
1. Some kind of mount for the PI/Touchscreen and maybe even one for the Phone. Several choices are available: [Here](https://www.amazon.com/Case-Official-Raspberry-Touchscreen-Display/dp/B01HV97F64/) or [here](https://www.amazon.com/GeeekPi-Transparent-Official-Raspberry-Touchscreen/dp/B071RD1G78/) or [here](https://www.amazon.com/Raspberry-Pi-7-Inch-Touch-Screen/dp/B01GQFUWIC/).
1. Stereo or amplifier to play music on car speakers. A [3.5mm male-to-male audio cable](https://www.amazon.com/AmazonBasics-3-5mm-Stereo-Audio-Cable/dp/B00NO73MUQ). The audio cable is optional [if you could get Bluetooth audio to work](https://github.com/htruong/crankshaft/wiki/Using-your-Bluetooth-stereo).
1. [If you want OK Google to work](https://github.com/htruong/crankshaft/wiki/Hidden-tips,-tricks,-settings,-etc.#ok-google), you need to buy a USB microphone. [Here is one](https://www.amazon.com/gp/product/B072Q2GH99/).

All the links above on Amazon are not affiliated and are linked for reference only. You are encouraged to search for better prices elsewhere and buy at local stores to support their businesses. Usually, MicroCenter has better prices on at least the Pi and the touchscreen.

If you buy on Amazon, I would encourage you to use http://smile.amazon.com and select a charity of your choice (If you don't have one in mind, please consider Free Software Foundation/FSF and Electronic Frontier Foundation/EFF).


Assemble the hardware
--

If you're confused with the touchscreen, [there is a guide here you can follow - Please read the "Building the Screen" section](https://thepihut.com/blogs/raspberry-pi-tutorials/45295044-raspberry-pi-7-touch-screen-assembly-guide).

![Assembled screen](https://cdn.shopify.com/s/files/1/0176/3274/files/assembly6_large.jpg?15351417580605066265)

_The assembled screen should look like this._

After connecting the ribbon cable, you'll need to connect two more additional wires.

Here are some helpful diagrams:

You'll see this:

![](https://user-images.githubusercontent.com/146489/40288973-e504d65c-5c83-11e8-9307-dab084eef8b2.jpg)

It corresponds to:

![](https://user-images.githubusercontent.com/146489/40288988-f0d603fc-5c83-11e8-9496-d288ef6f44c0.png)

You'll need to connect the 2 pins: Ground (GND/black) and 5V (red) to the 2 pins labelled GND and 5V of the touchscreen. Do not connect the two others as the tutorial above said, you do not need it (but it doesn't do anything bad if you do so correctly).

**Take extra caution when you connect the 5V/GND, because you might fry your screen/your Pi if you connect it wrong**. 

Write Crankshaft to your SD card
--

Go to the [releases](https://github.com/htruong/crankshaft/releases) section of Crankshaft and download the 500MB-or-so ZIP file to your computer.

Caveat: You can't drag the Crankshaft Zip file you downloaded to the SD card, it won't work :)

You need a software such as [Etcher](https://etcher.io/) to write the Crankshaft image to the SD card. It will ask you for the image you want to write, give it the ZIP file you downloaded and put the SD card in, then proceed to let Etcher write the image.

Finally, put the whole thing in and start your car, and connect your phone!

Customizing Crankshaft
--

Get a nice wallpaper for your car in the pictures section of the getCrankshaft homepage.

Refer to [Customizing Crankshaft](https://github.com/htruong/crankshaft/wiki/Customizing-Crankshaft) if you're more technically inclined.

Credits
-- 

Credits to https://www.reddit.com/user/Khyl for the materials list. Thanks to ETA PRIME/Youtube, Hoerlis Tutorials/Youtube for the video.

