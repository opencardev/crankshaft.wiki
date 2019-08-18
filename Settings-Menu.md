>_Note:_ Screenshots may look slightly different to what you see as they were taken whilst using X11 as opposed to EGL rendering. However they are accurate as at the Alpha2 (January 2019) release.

## General

![](https://i.imgur.com/kXpKfZO.png)

### Handedness of traffic

Which side of the road do you drive on in your region?

- `Left-hand drive`
- Right-hand drive

### Safety Warning

&#9744; Don't show again

### GUI

&#9745; Show clock

> Toggle display of the clock on the Crankshaft home screen (requires reboot).

&#9744; Start with classic gui

&#9744; Use big clock in classic gui (only if Show Clock enabled)

&#9744; Hide menu toggle button

&#9744; Show cursor (needs reboot)

### Transparency Tile GUI

`0.5`

### Brightness Day

`255`

### Brightness Night

`30`

### Media player defaults

&#9744; auto play

> Auto playback last played song on startup if available

&#9744; Show player window on auto play

## Video

![](https://i.imgur.com/qUEaBNx.png)

### Frame rate

- `30 FPS`
- 60 FPS

> Sets the refresh rate of the screen in Frames Per Second 

_Note:_ Some users have reported issues using 60 FPS.

### Resolution

- `480p`
- 720p ^
- 1080p ^

> Change this according to the resolution of your display. 

^ 720p and 1080p modes require activation within [Android Auto's _developer mode_](https://github.com/opencardev/crankshaft/wiki/Enabling-Android-Auto-developer-mode) (hidden by default) on your phone.

### Display

Layer index: `1` 

> Overrides how the Android Auto video feed is drawn. Typically `1` or `2` in EGL mode or `0` in X11 mode. This is set automatically by Crankshaft.

Margin width: `0`

Margin height: `0`

> Sets the video output overscan. HDMI screens should be left at `0`, VGA screens can use this to eliminate clipping or black bars.

### Android Auto Screen DPI

`140`
    
> This changes the size of the objects on the screen (Android Auto, not the main gui), soft buttons, cards, etc ... Larger values will increase the size.

## Audio

### Audio channels

![](https://i.imgur.com/TnLwsrM.png)

&#9745; Music channel

&#9745; Speech channel 

> Disable audio channel if you need custom audio routing e.g. via A2DP or AUX.

### Output backend

RT audio / `Qt`

> This setting may help with audio stuttering when using Android Auto over WiFI.

### Pulseaudio input / Output Device

> This will select the devices used by PulseAudio. Make sure you save the settings upon initial setup and/or if you change your audio hardware. This is needed to get the volume bars working.
>
>_Note:_ If PulseAudio did not detect any audio hardware, you get the note in the box. If audio hardware was detected, but not defined as PulseAudio's default hardware in `/etc/pulse/client.conf`, `not selected` is shown.

### Playback Volume

`52`

> Sets the audio volume

_Note:_ To prevent an ineffective initial volume level, if the current volume is lower than `STARTUP_VOL_MIN` (in `/boot/crankshaft/crankshaft_env.sh`) during startup, volume is reset to 50% as a failsafe.

### Capture Volume

`0`
 
> Set the volume for your audio input device (mic).

_Note:_ To prevent an ineffective initial volume level, if the current volume is lower than `STARTUP_VOL_MIN` (in `/boot/crankshaft/crankshaft_env.sh`) during startup, volume is reset to 50% as a failsafe.

> _If audio device is changed pulseaudio daemon will restart - reconnect bluetooth is needed to work again!_

## Input

![](https://i.imgur.com/2ZiNWjV.png)

### General

&#9745; Enable touchscreen

> Toggle touch screen input for the Raspberry Pi.

&#9744; Show cursor (needs reboot!)

> Enable a cursor for use with touch pad remote controls

### Button Controls Android Auto

- &#9744; Play [X]
- &#9744; Pause [C]
- &#9744; Toggle play [B]
- &#9744; Next track [N]
- &#9744; Enter [Enter]
- &#9744; Previous track [V]
- &#9744; Home [H]
- &#9744; Phone [P]
- &#9744; Call end [O]
- &#9744; Voice command [M]
- &#9744; Left [Left]
- &#9744; Right [Right]
- &#9744; Up [Up]
- &#9744; Down {Down]
- &#9744; Scroll wheel [1] / [2]
- &#9744; Back [Esc]

> Allows mapping of keyboard keys to Android Auto actions.

### Button Controls Media Player

&#9744; Enable Controls

- Play [X]
- Pause [C]
- Toggle Play [B]
- Home [H]
- Next track [N]
- Previous track [V]
- Next album [A]
- Previous album [L]

> Allows mapping of keyboard keys to Crankshaft Media Player actions.

## BT / WiFi

![](https://i.imgur.com/jIkKCUE.png)

### Bluetooth settings

&#9744; Set pairable for 120 seconds after startup 

> If checked and a Bluetooth adapter was selected under the CS HW tab, Crankshaft broadcasts that it is open for Bluetooth pairing requests for 2 minutes after startup. Beyond the initial 2 minute period, pairing mode can be enabled by tapping the `BT-Pairing` button located at the top, right of the Crankshaft home screen

[Remove all paired devices]

> Removes all Bluetooth pairs to clean up the system. Pushing save is not needed.

### Wifi Setup

- Country Code 

> Select the code that reflects the WiFi radio regulations in your area

&#9745; Enable

Start system in Hotspot Mode

&#9744; Enable

Show network info on mainscreen

### Wifi Mode

&#x25e6; Client Mode &#x2022; Run Hotspot

Force Client Network To Use

`not available`

### Network Information

IP-Address (eth0) `X.X.X.X`

IP-Address (wlan0) `X.X.X.X`

SSID: `CRANKSHAFT-NG|<Your Phone/Router>`

Password (default) `1234567890`

## CS Base

![](https://i.imgur.com/4SMonCy.png)

### System Information

- Version
- Build Date
- Free Memory
- CPU Frequency
- CPU Temp

_NOTE:_ This information is *not* realtime.

### CSSTORAGE Information

> Displays details of your USB storage device labeled `CSSTORAGE` (if present during boot)

### Screen Orientation

- Normal / `180°`

### Start Mode Openauto

- `EGL` / X11
 
> Sets the graphics display mode OpenAuto should use.

### Boot Screen

- `Animation`
- Classic
- Custom

### System Updates

[Check Now] Notify on main screen if available

### Timer

### Screen Off Timeout

`120` Seconds

> Minutes of inactivity before the screen goes black if no device is connected. Connecting a device will prevent this timeout from activating. Disconnecting your device will restart it.

_Note:_ If your screen goes to sleep tap the screen to reactivate and restart the timer. Also other inputs like keyboard can wake up the screen by hitting the "anykey" :-)

&#9744; Disable

> Permanently disable the timeout

&#9744; use screensaver

> Allows the use of a screensaver instead of just turning off the screen

### Shutdown Timeout

`60` Minutes

> If a device does not connect to Crankshaft, the number of minutes before Crankshaft will automatically shut down. Connecting a device will prevent this timeout from activating. Disconnecting your device will restart it.

&#9744; Disable

> Disable the shutdown timeout

> _Changes in this tab needs reboot to take effect!_

## CS Env

![](https://i.imgur.com/W6iUOr5.png)

### GPIO Settings (only working if enabled)

&#9745; Enable GPIO

- Dev Mode `4`

- Invert Pin `15`

- X11 Pin `13`

### Standalone GPIO Settings (working if set)

- Android Pin `---`

- [Ignition Pin](https://github.com/opencardev/crankshaft/wiki/Boot,-reboot-and-shutdown-the-Pi-with-ignition-key) `---`

- Delay `60`

- Rearcam Pin `---`

- DayNight-Pin `---`

- Unused `---`

### Debugmode

- Disabled
- `Enabled`

[Create Log]

> Create a debug.zip file for submission with any issues you need to create

### Custom Brightness Command

`Disabled`

### Auto Day / Night

_Note:_ Requires configured realtime clock (RTC) hardware.

- Start Day `8`

> The hour when Day mode starts

- Start Night `18`

> The hour when night mode starts

&#9745; Disable

## CS HW

![](https://i.imgur.com/ESlrYqx.png)

### System time

Hour 

Minute

[Set current time now!]

[NTP Sync]

### Hardware Setup

> Set up additional hardware attached on top (HAT) devices you may have installed, including selected digital to analogue converters (DAC) and realtime clocks (RTC).

### DAC

`Raspberry Pi - Onboard`

> This list contains the DAC devices Crankshaft can set up. If a supported DAC is detected, it will be pre-selected from this list.

> To set it up your DAC, check the box `Exec setup on save` and save.

_Note:_ If you select `custom` the default input and output devices are removed from Pulseaudio `/etc/pulseaudio/client.conf` and volume control sliders will not work because Crankshaft doesn't know which device should be controlled. The config for Crankshaft-supported DACs will be removed from `/boot/config.txt`.

### RTC

`none`

> This list contains the RTC devices Crankshaft can set up. If a supported RTC is detected, it will be pre-selected from the list. To set it up select your RTC, check the box `Exec setup on save` and save.

_Note:_ If you select `none` the RTC config will be removed.

### Timezone

`Africa/Abidjan`

> To set your timezone after selecting it, check the box `Exec setup on save` and save.

### RPi-Cam

- `none`
- enabled

> Toggle RPi-Cam module

&#9744; FlipX

&#9744; FlipY

Rotation &deg; `0`

Resolution `720`

> Adjust RPi-Cam (reversing camera) settings

### Bluetooth

- `none`
- builtin
- external

> Here you can select the internal Raspberry Pi Bluetooth adaptor, an external Bluetooth adapter, or none.

### SDCard OC

- `disabled`
- enabled (This can cause damaged sdcard - use at your own risk!)

> Provides the option to overclock (OC) your MicroSD card to potentially improve system performance.

### Lightsensor

- `none`
- enabled (tsl2561)

> Enable a device using the [AMS TSL2561 Ambient Light Sensor](https://ams.com/tsl2561), if such a device is connected to your system