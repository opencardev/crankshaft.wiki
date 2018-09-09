## General

### Handedness of traffic

Which side of the road do you drive on in your region?

- `Left-hand drive`
- Right-hand drive

### GUI

- &#9745; Show clock

Toggle display of the clock on the Crankshaft home screen (requires reboot before activation).

- Use classic gui on startup

- Use big clock in classic gui (only if show clock enable

### Transparency Tile GUI on Startup

`0.5`

## Video

### Frame rate

- 30 FPS
- `60 FPS`

Sets the refresh rate of the screen in Frames Per Second 

_WARNING:_ Some users have reported issues using 60 FPS.

### Resolution

- `480p`
- 720p ^
- 1080p ^

Change this according to the resolution of your display. 

^ 720p and 1080p modes require activation within Android Auto's _Developer mode_ (hidden by default) on your phone.

### Display

- Layer index: `1` 

Overrides how the video feed from Android Auto is drawn. Typically 1 or 2 on EGL and 0 on X. This is set automatically by Crankshaft.

- Margin width: `0`

- Margin height: `0`

Sets the video output overscan. HDMI screens should be left at `0`, VGA screens can use this to eliminate clipping or black bars.

### Android Auto Screen DPI
    
This changes the size of the objects on the screen (Android Auto, not the main gui), soft buttons, cards, etc ... Larger values will increase the size.

`140`

## Audio

### Audio channels

- &#9745; Music channel

- &#9745; Speech channel 

Toggle audio channel output between Raspberry Pi and phone.

Disable one or both of these if you want to use your car’s built in Bluetooth to handle music and/or voice prompts.

### Output backend

- RT audio / `Qt`

This setting may help with audio stuttering with wireless Android Auto connections.

### Pulseaudio input / Output Device

This will select the devices used by Pulseaudio. Make sure you save the settings upon initial setup and/or if you change your audio hardware. This is needed to get the volume bars working.

_NOTE:_ If no audio hardware is detected by Pulseaudio you get the note in the box. 
If audio hardware is detected, but was not defined to use as default for Pulseaudio in `/etc/pulse/client.conf`, `not selected` is shown.

### Playback Volume

`100`

Set the audio volume

_NOTE:_ To prevent an ineffecive initial volume level, if the current volume is lower than `STARTUP_VOL_MIN` (in `crankshaft_env.sh`) during startup, volume is reset to 50% as a failsafe.

### Capture Volume
 
Set the volume for your audio input device (mic).

_NOTE:_ To prevent an ineffecive initial volume level, if the current volume is lower than `STARTUP_VOL_MIN` (in `crankshaft_env.sh`) during startup, volume is reset to 50% as a failsafe.

## Input

- &#9745; Enable touchscreen

Toggle touch screen input to the Raspberry Pi.

### Buttons

- &#9744; Play
- &#9744; Pause
- &#9744; Toggle play
- &#9744; Next track
- &#9744; Previous track
- &#9744; Home
- &#9744; Phone
- &#9744; Call end
- &#9744; Voice command
- &#9744; Left
- &#9744; Right 
- &#9744; Up
- &#9744; Down
- &#9744; Scroll wheel
- &#9744; Back
- &#9744; Enter

Allows mapping of keyboard keys to Android Auto actions.

## Wireless

### Bluetooth settings

- &#9745; Set pairable on startup (120 secs) 

If checked and a Bluetooth adapter was selected under the CS HW tab, the system is pairable via Bluetooth for a time of 2 minutes after startup. Beyond the initial two minute period, pairing mode can be enabled through by tapping `BT-Pairing` on top right of the Crankshaft home screen.

- Used Address

Shows the MAC address of the Bluetooth adapter currently in use.

- `Remove all paired devices`

Removes all Bluetooth pairs to clean up the system. Pushing save is not needed.

### Wifi client settings

- Used SSID

### Hotspot settings

- &#9744; Enable Hotspot

If checked a hotspot will be activated while in dev mode or debug mode. 

_NOTE_: Enabling Hotspot mode disables WiFi client mode.

## CS Base

- **System information**<br>
    Shows system informations like version, cpu speed, cpu temp etc. - No live update.

- **Screen Orientation**<br><br>
    **Normal**<br>
    No rotation<br>
    **180° Rotated**<br>
    Rotate screen 180°

- **Start Mode Openauto**<br><br>
    **EGL**<br>
    Start openauto in egl mode without x11 server<br>
    **X11**<br>
    Start openauto inside an x11 server

- **Auto day/night**<br>
  This values are only working if your system has a configured real time clock.
    **Start Day**<br>
    The hour day starts for you

    **Start Hour Night**<br>
    The hour night starts for you

- **Timer**<br><br>
    **Shutdown Timeout**<br>
    Set the timeout the system will shutdown if no device is connected. Connecting a device will stop it.
    Disconnecting your device will restart it.<br>
    **Disable**<br>
      Permanently disable the timeout

    **Screen Off Timeout**<br>
    Set the timeout the screen goes black if no device is connected. Connecting a device will stop it.
    Disconnecting your device will restart it.<br>
    _NOTE:_ If your screen goes to sleep tap on screen to reactivate and restart the timer. Also other inputs like
    keyboard cann wakeup the screen by hitting the "anykey" :-).<br>
      **Disable**<br>
      Permanently disable the timeout

## CS Env

## CS HW

- **Hardware Setup**<br><br>
  Here you can setup your additional hardware like audio dac's and rtc.

    **DAC**<br>
    This list contains the dac's where CS-NG knows how to setup. If a known dac is configured the box is preselected.<br>
    To set it up select your dac, check the box `Exec setup on save` and push button save.<br><br>
    _Note:_ If you select `custom` the default input and output device is removed from pulseaudio<br>
            client.conf. In this case the volume control sliders won't work cause CS-NG doesn't know<br>
            which device should be controlled.<br>
            The config for dac's known by CS-NG will be removed from /boot/config.txt

    **RTC**<br>
    This list contains the rtc's where CS-NG knows how to setup. If a known rtc is configured the box is preselected.<br>
    To set it up select your dac, check the box `Exec setup on save` and push button save.<br><br>
    _Note:_ If you select `none` the rtc config will be removed.<br>

    **Timezone**<br>
    Select your timezone.<br>
    To set it up select your timezone, check the box `Exec setup on save` and push button save.<br>

    **RPi-Cam**<br>
    Enable/disable RPi-Cam module.<br>

    **Bluetooth**<br>
    Here you can select using the inernal/external bluetooth adapter or none.<br>