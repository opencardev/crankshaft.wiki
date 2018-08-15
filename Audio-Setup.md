## Using default Raspberry Pi audio

1.  Nothing special to do on fresh installations

## Using a USB audio card


1. Make sure your device is supported by linux/raspbian
2. Connect the USB device to your Raspberry Pi before startup

## Using a GPIO-connected audio device

1. Install the DAC to your Raspberry Pi before startup
2. If your DAC is supported by CS-NG you can finalize the hardware setup in Settings (gear icon), `CS HW` tab, `DAC`, `select your DAC`, check `Exec on save`, save settings and reboot.
The required lines in the `config.txt` file, such as `dtoverlay=example`, will be added for you.
3. Alternatively you can use the Crankshaft Management Tool via a terminal to set up supported DACs.
4. If your DAC is not supported by CS-NG you will have to set it up yourself<br><br>

## Generally: Tell CS-NG which audio devices to use

1. Make sure you have rebooted your system after setting up your hardware via the GUI to be sure the required dtoverlays for your hardware are loaded
2. Enter `gui -> settings -> audio -> pulseaudio input/output device`
3. Select your output and input device
4. Set the volume you wish to use for playback and capture
5. Save

Pulseaudio will now use your selected audio device if you connect your phone.


