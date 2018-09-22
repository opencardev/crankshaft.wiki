## Using default Raspberry Pi audio

Nothing special to do on fresh installations

## Using a USB audio card

1. Make sure your device is supported by Raspbian
2. Connect the USB device to your Raspberry Pi before startup

## Using a GPIO-connected audio device

1. Install the DAC to your Raspberry Pi before startup
2. If Crankshaft supports your device, finalize the hardware setup in Settings (gear icon), `CS HW` tab, `DAC`, `select your DAC`, check `Exec on save`, save settings and reboot
The required `/boot/config.txt` lines (`dtoverlay=example`) will be added for you

If your DAC is not supported by CS-NG you'll have to set it up yourself.

## Tell Crankshaft which audio devices to use

1. Make sure you have rebooted your system after setting up your hardware via the GUI to be sure the required device tree overlays (drivers) are loaded
1. Tap the gear icon at bottom right to enter Settings
1. Select the Audio tab
1. Within the `Pulseaudio input/output device` section, select your output and input device
1. Set the volume you wish to use for playback and capture
1. Save

Pulseaudio will now use your selected audio device if you connect your phone.