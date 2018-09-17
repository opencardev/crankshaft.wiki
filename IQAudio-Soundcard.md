# You don't need all of these steps if you're using Crankshaft-NG, just select your soundcard and reboot if you're on NG

To get the IQAudio pHAT GPIO Soundcard to work, you will need to tweak a few settings in the OS, please follow the following steps
1. Remove the SD Card from the Pi, use a card reader to edit config.txt
1. Please add `dtoverlay=iqaudio-dacplus` to config.txt
1. Please add or uncomment the following lines in config.txt
```
dtparam=i2c_arm=on
dtparam=i2s=on
dtparam=spi=on
```


4. Please **remove** or **comment out** `dtparam=audio=on`
1. Put your Pi into console mode, please see [here](https://github.com/opencardev/crankshaft/wiki/Crankshaft-dev-mode) for more info
1. Use `sudo apt update` and `sudo apt install wiringpi` to install wiringpi, however it should come preinstalled
1. Use `sudo nano /etc/rc.local` to edit the startup script
1. Add `gpio mode 3 out` and `gpio write 3 1` before `exit 0`
1. Reboot and use `speaker-test -c 5 -twav` to test your setup, the speaker should play `front left` `front right` `rear left` `rear right` and `front centre`
1. If the previous step returns no issue, use `sudo nano /boot/crankshaft/crankshafe_env.sh` and change DEV_MODE back from **1** to **0**

## Troubleshooting
If you cannot get the sound card to be detected or the sound card does not produce any sound
1. Make sure that the sound card is being sat on the Pi correctly
1. unplug the display's SDA and SCL cables if you have them plugged in, those are useless and was designed for old versions of Raspberry Pis.
1. Please attempt rebooting the Pi
1. Try the steps above on another OS or another Pi

If you still cannot use the sound card after removing the cables, you might have received a DOA unit, please contact your retailer.
If your sound card can output sound on another Pi, then their might be a problem with your GPIO, it might be burned out from a short or ESD.