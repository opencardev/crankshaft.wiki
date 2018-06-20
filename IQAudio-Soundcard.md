To get the IQAudio pHAT GPIO Soundcard to work, you will need to tweak a few settings in the OS, please follow the following steps
1. Remove the SD Card from the Pi, use a card reader to edit config.txt
1. Please add `dtoverlay=iqaudio-dacplus` to config.txt
1. Please add or uncomment `dtparam=i2s=on` to config.txt
1. Please **remove** or **comment out** `dtparam=audio=on`
1. Put your Pi into console mode, please see [here](https://github.com/opencardev/crankshaft/wiki/Crankshaft-dev-mode) for more info
1. Use `sudo apt update` and `sudo apt install wiringpi` to install wiringpi, however it should come preinstalled
1. Use `sudo nano /etc/rc.local` to edit the startup script
1. Add `gpio mode 3 out` and `gpio write 3 1` before `exit 0`
1. Reboot and use `speaker-test -c 5 -twav` to test your setup, the speaker should play `front left` `front right` `rear left` `rear right` and `front centre`
1. If the previous step returns no issue, use `sudo nano /boot/crankshaft/crankshafe_env.sh` and change DEV_MODE back from **1** to **0**