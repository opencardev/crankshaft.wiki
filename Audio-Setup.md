## Using default Raspberry Pi audio

1.  Nothing special to do on fresh installations.

## Using a USB audio card

1. Connect the usb device to your rpi before startup.
2. Make sure you are using a device which is supported by linux/raspbian.

## Using a GPIO-connected audio device

1. Install the dac to your rpi before startup.
2. If you dac is supported by CS-NG you can finalize the hardware setup in<br>
  `gui -> settings -> CS HW -> DAC` -> `select your DAC`, check `Exec on save`<br>save settings and reboot.
  This will enter the required lines in the `config.txt` file, such as `dtoverlay`, etc.
3. As alternate you can use the Crankshaft Management Tool in shell to setup supported DACs.
4. If your DAC is not supported by CS-NG you will have to set it up yourself<br><br>

## Generally: Tell CS-NG which audio devices to use

1. Make sure you have rebooted your system after setup hardware via gui to be sure needed dtoverlays are loaded to activate your hardware.
2. Enter `gui -> settings -> audio -> pulseaudio input/output device`
3. your output and input device
4. Set the volume you wish to use for playback and capture
5. Save

Pulseaudio will now use your selected audio device if you connect your phone.


