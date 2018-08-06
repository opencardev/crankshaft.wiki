<b>* First installation  </b>

- Download the zip of the latest version available here: <a href="https://github.com/opencardev/crankshaft/releases">Download</a>
- Unpack the zip to a temp location
- Write the .img file for example with Win32DiskImager (on windows) to your sdcard und put it back in to your pi.

Thats it.

<b>* Updating your NG installation</b>

Note: Don't remove the usb stick during the whole flash process until system is up in normal mode again!

You have 2 ways to do.
- You can do it the old style with manual flashing but this way you have to setup again your system
  configs. Not the best solution...
- You can upgrade your system via usb stick - the recommended way to preserve your general system setup.

<b>* How you can upgrade your system with an usb stick</b>

- Place the downloaded zip on a usb stick (must be fat32/ext3/ext4 formated and min 2GB)
  As alternate you can place the unpacked .img and the .md5 file on the stick to save time for unpacking on the stick)
- Power off your system
- Plug in your stick
- Power on
- During startup the usb stick which is containing your zip (or .img and the .md5) will be detected.
- If flash file is a zip it will be unpacked to the usb stick.
- Now the system is preparing the flash mode and backing up default config files.
  After finish it will reboot into flash mode.
- The system starts now to flash the sd card.
- After successfull flash the config.txt and crankshaft_env.sh will be restored to preserve display is working
  again if custom settings are needed for your display.
- System is rebooting again in normal mode.
- During first boot some intial setups are done including resizing your sdcard.
- After initial setup your backup is restored from usb stick.
- Now all is done and your system will boot normal with the new software version.
- The usb stick is not longer needed and can be removed.

_**Some notes:**_

The system will flash every version different from current installed - there is no lock for up and downgrading.
But if you switch back to older versions there is no guarantee that all will work fine.

**Special info (what will be backed up during flash):**

- /boot/config.txt
- /boot/crankshaft/crankshaft_env.sh
- /boot/crankshaft/gpio2kbd.cfg
- /boot/crankshaft/startup.py
- /boot/crankshaft/startup.sh
- /boot/crankshaft/triggerhappy.conf
- /boot/crankshaft/brightness
- /boot/crankshaft/brightness-night
- /boot/crankshaft/volume
- /boot/crankshaft/capvolume
- /boot/crankshaft/openauto.ini
- /boot/crankshaft/wallpaper.png
- /boot/crankshaft/wallpaper-night.png
- /boot/crankshaft/wallpaper-devmode.png
- /boot/crankshaft/wallpaper-devmode-night.png
- /etc/timezone
- /etc/X11/xorg.conf.d/99-calibration.conf
- /etc/pulse/client.conf

<b>* Flash same version again</b>

If you have any reason to flash again same version (possible caused by demaged system) you can place a file
called `FORCE_FLASH` on same stick like the zip (or .img and the .md5).
The flash mode will now ignore the version check and flash it.