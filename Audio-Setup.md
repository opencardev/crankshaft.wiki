<b>* Use OnBoard Audio</b>

- Nothing special to do on fresh installations.

<b>* USB Audio Card Installation</b>

- Connect the usb device to your rpi before startup.
- Make sure you are using a device which is supported by linux/raspbian.

<b>* GPIO Connected Audio Card Installation</b>

- Install the dac to your rpi before startup.
- If you dac is supported by CS-NG you can finalize the hardware setup in<br>
  `gui -> settings -> CS HW -> DAC` -> `select your DAC`, check `Exec on save`<br>save settings and reboot.
  This will enter the required lines in the `config.txt` file, such as `dtoverlay`, etc.
- As alternate you can use the Crankshaft Management Tool in shell to setup supported DACs.
- If your DAC is not supported by CS-NG you will have to set it up yourself<br><br>

<b>* General: Tell CS-NG Which Audio Devices To Use</b>

- Make sure you have rebooted your system after setup hardware via gui to be sure needed dtoverlays are loaded to activate your hardware.
- Enter `gui -> settings -> audio -> pulseaudio input/output device`
- Select your output and input device
- Set the volume you wish to use for playback and capture
- Save

Pulseaudio will now use your selected audio device if you connect your phone.


