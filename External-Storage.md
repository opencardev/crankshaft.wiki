## External Storage / CSSTORAGE

By default the system is running in read only to prevent from demages caused by hard power off.
Depending on this no write access is allowed to the sdcard in normal mode.

To release an option to write data permamently the CSSTORAGE was released.

How to use?
- You have to add a USB stick (format must be `fat32`, `ext3` or `ext4`) where first partition is labeled `CSSTORAGE`
- The stick will be mounted automatically during boot to /media/CSSTORAGE in rw mode
- Possible demages of filesystem will be detected and repaired of possible

Usage:
- Currently the CSSTORAGE is used for dashcam recordings and Kodi home folder (linked to /home/pi/.kodi)