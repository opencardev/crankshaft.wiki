## Using built-in Raspberry Pi audio

If you're using the built-in Raspberry Pi audio, with a fresh Crankshaft installation, setup is not required.

## Using a USB audio card

1. Make sure your device is supported by Raspbian
2. Connect the USB device to your Raspberry Pi before startup

## Using a supported GPIO-connected DAC

Please note: if your DAC is not supported you'll have to set it up yourself.

1. Attach the DAC to your Raspberry Pi
1. Boot into Crankshaft
1. Towards the top right of screen, tap the gear icon tile to enter Settings
1. Tap the `CS HW` tab
1. Choose your audio device from the `DAC` list within the `Hardware Setup` section
1. Tick `Exec hardware setup on save`
1. Tap the `Save` button
1. Reboot Crankshaft

## Tell Crankshaft which audio devices to use

1. Make sure you have rebooted your system (to ensure the required device tree overlays - drivers - are loaded)
1. Towards the top right of screen, tap the gear icon tile to enter the Settings app
1. Tap the Audio tab
1. Within the `Pulseaudio Input / Output Device` section, select your Output and Input devices from each list
1. Set the `Playback Volume`
1. Set the `Capture Volume` 
1. Tap the `Save` button

PulseAudio will now use your selected audio device when you connect your phone.