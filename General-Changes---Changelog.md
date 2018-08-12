Starting with CS-NG a lot of things has changed and enhanced.

The system got a full redesign not longer based on a prepacked raspbian lite image
to skip cleaning up unwanted packages arriving with this.

It is now build with the pi-gen system using debootstrap.

If you are coming from classic crankshaft don't copy config files etc. cause some params has changed - do a clean start.

As you can imagine the doc for a new system - which is still fast growing up - needs a lot of time
and can't be really up to date until a stable release has arrived.

<b>Whats generally new?</b>

- A new management tool for a central and userfriendly system handling.
- The system can now be updated via usb stick - no need to remove the sd card anymore.
- A external storage is now usable for kodi home folder and dashcam recordings in read write mode.
- Screen wake up by touching it afer is has gone blanked.
- Only two timers for auto off screen and auto shutdown.
- Debug mode starting with Pre4.

Changelog:

<b>Pre1 | 2018-07-01-crankshaft-ng-C223D7B.zip (1st publiched pre release)</b>

- Added day/night switching to OpenAuto GUI. It also triggers android auto to day/night on connect.
- Dashcam/Rearcam with Rpi cam module.
- Wifi client / Hotspot in dev mode.

<b>Pre2 | 2018-07-08-crankshaft-ng-D28B897.zip</b>

- Rework external storage "RECORD" to "CSSTORAGE" to also address #133
  Now a permanent storage is available for system
- Serial usage for Backup/Restore on system flash
- Add "max_usb_current=1" as default to config.txt
- Fix a bug in Tap2wake service (possible adressing display not responding issues)
- Added autoapp_helper to set/get system values via gui
- Custom motd message
- Including gpio trigger service to show/hide rearcam by external signal
- Including timer startup service to get timer started on boot
- New settings tab "crankshaft ng" with system information and controls (will be extended from time to time)
- Including high experimental volume controls for master playback and capture
- Including additianl redirects to tmpfs
- Fix audio volume restore by changed handling

<b>Pre3 | 2018-07-13-crankshaft-ng-9B0FBA9.zip </b>

- Fixes / cleanups
- Extended settings with full config for gpio's | day/night time | egl/x11 | flipped/unflipped | timer adjustment
- Single gpio's can now be disabled by setting to 0
- Auto update crankshaft_env.sh with new params if added
- Failsafe rtc
- Gui rework
- Performance tuning os

<b>Pre4 | 2018-08-03-crankshaft-ng-937374A.zip</b>

- Hardware-Setup via gui / Setup for audio DAC's and RTC's can be done via gui
- IQaudIO DAC's added / some general setup optimizations for dac's
- Rework audio hardware handling / Now all is handled by pulseaudio - you MUST select input/output device in settings
  Default input and output for pulseaudio is released via client.conf
- Custom brightness command added / brightness value can be redirected to custom command (if enabled it is shown in settings)
- Disabled watchdog in dev mode to prevent from reboots on long apt installs
- Screen and shutdown timer can now be permanent disabled via gui
- Make debug mode available via gui - System can boot into debug mode. In this state system runs in normal state (read only,
  timers active etc.) but allows network connection and you get a button on mainscreen to create a debug log which collects
  a lot of system informations and configs. A zip called debug.zip is placed on /boot after creation. Passwords from
  wifi will be cleaned. If you have problems which can't be identified create it and add the zip to issues.
- More agressiv handling and failsaves for CSSTORAGE to prevent from unavailable state after corruption (auto fsck etc.)
- Added shutdown by ignition - GPIO must be low for Delay time to trigger shutdown
- Ignition shutdown and timer shutdown will now save last settings/status.

<b>Pre5 | 2018-08-10-crankshaft-ng-56D1948.zip</b>

- Brightness slider not accessible fixed
- Reorganize settings menu
- Lock settings menu during system config is in progress
- Wifi client and hotspot setup added to settings - Bluetooth tab renamed to Wireless to combine bluetooth and wifi
  (to enter passwords use physical keyboard - no on-screen-keyboard available)
- Failsave for 0% volume on startup
- Pulseaudio limit to prevent from volume > 100%
- Cleanup pulsaudio config
- Hardware setup is now optional and not auto executed on save - Select checkbox if hardware setup should be done on save
- Fixes for custom brightnes command
- Openauto is now using brightness values from crankshaft_env.sh for slider min/max/step - current value is visible on slider
- Fixes for audioinjector setup and gui match
- Timezone is now setable without rtc
- Fixed startup state day/night if rtc is used
- For kodi-users: gui will now show a black image during kodi is running
  This prevents from unwanted openauto gui parts behind videos or dimmed kodi gui

<b>Pre5-1 | 2018-08-11-crankshaft-ng-38F2EEF.zip</b>

- Removed handling of wifi credentials. This caused some breaks - sorry.
  Only the ssid which is configured is shown now. Setup must be done like
  before in crankshaft_env.sh.
- Setup for RPi-Cam module was added.
