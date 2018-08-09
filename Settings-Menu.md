<b>* General</b>
- **Handedness of traffic**
    Change this based on the direction of traffic in your country.
- **Show clock**
    Enables/Disables the clock display. This needs a reboot cause it's not dynamic used.

<b>* Video</b>
- **Frame rate**
    Sets the refresh rate of the screen.
    WARNING: Some users have reported issues using 60 fps.

- **Resolution**
    Change this according to the resolution of your display.

- **Display**
    **Layer index**
    Overrides how the video feed from Android Auto is drawn. Typically 1 or 2 on EGL and 0
    on X. This is set automatically by Crankshaft.

    **Margin width / Margin height**
    Sets the video output overscan. HDMI screens should be left at 0, RCA screens can use
    this to eliminate clipping or black bars.

    **Screen DPI**
    This changes the size of the objects on the screen (android auto not the main gui), soft buttons, cards, etc...
    Larger values will increase the size.

<b>* Audio</b>
- **Audio channels**
    Toggle audio channel output between Raspberry Pi and phone.
    Disable one or both of these if you want to use your car’s built in Bluetooth to handle
    music and/or voice prompts.

- **Output backend**
    This setting may help with audio stuttering with wireless Android Auto connections.

- **Pulseaudio input / output**
    This will select the used devices by pulseaudio. Make sure you will save the settings on new setup or after
    changed audio hardware. This is needed to get the volume bars working.

- **Playback volume**
    Set the volume for audio output device.

- **Capture volume**
    Set the volume for audio input device (mic).

<b>* Input</b>

- **Enable touchscreen**
    Enables/Disables the touch screen input to the Raspberry Pi.

- **Buttons**
    Allows mapping of keyboard keys to Android Auto actions.

<b>* Wireless</b>

- **Bluetooth adapter**
    **Disable Bluetooth**
    Leave this checked if your car has built in Bluetooth and you want to continue using it
    for phone calls.

    **Use local adapter**
    Use the Bluetooth adapter built into the Raspberry Pi. Currently won't work for calls depending by missing HFP
    support of the bcm chip.

    **Use external adapter**
    Use a USB Bluetooth dongle, you must provide the MAC address of the physical adapter.

<b>* CS Base</b>

- **System information**
    Shows system informations like version, cpu speed, cpu temp etc. - No live update.

- **Screen Orientation**<br>
    **Normal**
    No rotation<br>
    **180° Rotated**
    Rotate screen 180°

- **Start Mode Openauto**<br>
    **EGL**
    Start openauto in egl mode without x11 server<br>
    **X11**
    Start openauto inside an x11 server

- **Auto day/night**
  This values are only working if your system has a configured real time clock.
    **Start Day**
    The hour day starts for you

    **Start Hour Night**
    The hour night starts for you

- **Timer**<br>
    **Shotdown Timeout**
    Set the timeout the system will shutdown if no device is connected. Connecting a device will stop it.
    Disconnecting your device will restart it.<br>
    **Disable**
      Permanently disable the timeout

    **Screen Off Timeout**
    Set the timeout the screen goes black if no device is connected. Connecting a device will stop it.
    Disconnecting your device will restart it.
    Note: If your screen goes to sleep tap on screen to reactivate and restart the timer. Also other inputs like
    keyboard cann wakeup the screen by hitting the "anykey" :-).<br>
      **Disable**
      Permanently disable the timeout

<b>* CS Env</b>

<b>* CS HW</b>

