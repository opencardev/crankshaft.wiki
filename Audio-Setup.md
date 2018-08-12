<b>* Use OnBoard Audio</b>

- Nothing special to do on fresh installations.

<b>* USB Audio Card Installation</b>

- Connect the usb device to your rpi before startup.
- Make sure you are using a device which is supported by linux/raspbian.

<b>* GPIO Connected Audio Card Installation</b>

- Install the dac to your rpi before startup.
- If you dac is supported by CS-NG you can finalize the hardware setup in<br>
  `gui -> settings -> CS HW -> DAC` -> `select your DAC`, check `Exec on save`<br>save settings and reboot.
  This will enter the needed entries in config.txt for dtoverlay etc.
- As alternate you can use the Crankshaft Management Tool in shell to setup supported DAC's.
- If your DAC is not known by CS-NG you have to setup config.txt yourselve.<br><br>

<b>* General: Tell CS-NG Which Audio Devices To Use</b>

- Make sure you have rebooted your system after setup hardware via gui to be sure needed dtoverlays are loaded
  to activate your hardware.
- Enter `gui -> settings -> audio -> pulseaudio input/output device`
- Selct your output and input device to use
- Select volume to use for playback and capture
- Save
- Pulseaudio will now use your selected audio device if you connect your phone.


