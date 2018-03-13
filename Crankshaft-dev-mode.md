Development mode
--

*This page is being written. There will be more interesting features regarding the dev mode, check back this page later for more tips and tricks.*

As Crankshaft is designed as a "plug-n-play" solution, it mostly doesn't need to be configured. But if you want to dig deeper, you could do so by starting it in dev mode. This feature is offered on image 2018-03-05 or later.

To enable dev mode, put a jumper on GPIO4/Ground (Pin 07-09). Then start the system, then wait for it to restart. Voila! You're in dev mode. The screen is black! You can now plug a keyboard to type directly or SSH into the system.

Use default username `pi` and password `raspberry`. 

To quit dev mode, remove the jumper, then issue `sudo reboot`. It will reboot twice, and you'll be out of dev mode.

- It will enable network services that are normally not enabled.
- It will mount the system in the read-write mode so your changes are saved.
- It will not start the head unit app automatically until you ask it to (issue `sudo systemctl start autoapp.service`). 
- It will enable the OpenSSH daemon. Plug a wired connection in, and you can SSH into the system (on Mac & Linux, `ssh pi@crankshaft`, on Windows, use PuTTY).
- Note: Every time you enable dev mode, it will generate a new key. When you SSH in, your computer might warn you about changed host signatures - that's OK. Just remove the old sigs so it doesn't complain anymore.


Building OpenAuto in dev mode
--

Yes you can: See here - https://github.com/htruong/crankshaft/wiki/Building-the-binary-blobs#building-openauto


Run OpenAuto under X11
--

If you use a custom screen or touch layer, it probably will have a better chance to work if you use X11. From image alpha 0.1.7 2018-03-10 on, if you want to start OpenAuto under X11, put a jumper on GPIO26-Ground (that the two pins next to each other at the very end of the first row). 

You don't need to worry about activating the dev mode or anything, just do this and it will boot into X11.