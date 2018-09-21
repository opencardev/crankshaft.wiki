Starting with CS-NG a lot of things have changed or received enhancement.

Crankshaft is no longer based on Raspbian Lite so there's no need to clean unwanted packages anymore.

Crankshaft is now built with the pi-gen system using debootstrap.

If you are coming from Classic Crankshaft, don't copy config files etc. because some params have changed. Best to do a clean install.

As you can imagine, the documentation for a new, rapidly-growing distribution takes a lot of time
and can't really be up to date until a stable release has arrived.

## What's generally new?

- A new management tool for central, user-friendly settings  management
- Crankshaft can now be updated via a USB stick, no need to remove the SD card anymore
- External storage is now usable for the Kodi home folder and dashcam recordings in read write mode
- The screen will now wake up if you touch it after it has gone blank
- Only two timers for auto off screen and auto shutdown
- Debug mode starting with Pre4

## Changelog:

<b>Pre1 | 2018-07-01-crankshaft-ng-C223D7B.zip (1st publiched pre release)</b>

- Added day/night switching to OpenAuto GUI. It also triggers Android Auto to day/night on connect.
- Dashcam/Rearcam with Rpi cam module
- WiFi client / Hotspot in dev mode

<b>Pre2 | 2018-07-08-crankshaft-ng-D28B897.zip</b>

- Rework external storage "RECORD" to "CSSTORAGE" to also address #133
  Now permanent storage is available for system
- Serial usage for Backup/Restore on system flash
- Add `max_usb_current=1` as a default setting in `config.txt`
- Fixed a bug in Tap2wake service (possible adressing display not responding issues)
- Added autoapp_helper to set/get system values via GUI
- Custom MOTD message
- Inclusion of a GPIO trigger service to show/hide rearcam via an external signal
- Inclusion of a timer startup service to get timer started on boot
- New settings tab "crankshaft ng" with system information and controls (will be extended from time to time)
- Inclusion of highly experimental volume controls for master playback and capture
- Inclusion of additional redirects to tmpfs
- Fixed audio volume restore by changed handling

<b>Pre3 | 2018-07-13-crankshaft-ng-9B0FBA9.zip </b>

- Fixes / cleanups
- Extended settings with full config for GPIOs | day/night time | EGL/X11 | flipped/unflipped | timer adjustment
- Single GPIOs can now be disabled by setting to 0
- Auto update `crankshaft_env.sh` with new params if added
- Failsafe rtc
- GUI rework
- Performance tuning OS

<b>Pre4 | 2018-08-03-crankshaft-ng-937374A.zip</b>

- Hardware setup via GUI / Setup for audio DAC's and RTC's can be done via GUI
- IQaudIO DAC's added / some general setup optimizations for DAC's
- Rework audio hardware handling / Now all is handled by pulseaudio - you MUST select input/output device in settings
  Default input and output for pulseaudio is released via `client.conf`
- Custom brightness command added / brightness value can be redirected to custom command (if enabled it is shown in settings)
- Disabled watchdog in dev mode to prevent reboots on long `apt` installs
- Screen and shutdown timer can now be permanent disabled via GUI
- Make debug mode available via GUI - System can boot into debug mode. In this state system runs in normal state (read only,
  timers active etc.) but allows network connection and you get a button on mainscreen to create a debug log which collects a lot of system information and configuration details. A zip called `debug.zip` is placed in `/boot` after creation. Passwords from WiFi will be cleaned. If you have problems which can't be identified create an Issue with the `zip` attached
- More aggressive handling and failsaves for CSSTORAGE to prevent from unavailable state after corruption (auto `fsck` etc.)
- Added shutdown by ignition - GPIO must be low for Delay time to trigger shutdown
- Ignition shutdown and timer shutdown will now save last settings/status

<b>Pre5 | 2018-08-10-crankshaft-ng-56D1948.zip</b>

- Brightness slider not accessible fixed
- Reorganize settings menu
- Lock settings menu during system config is in progress
- WiFi client and hotspot setup added to settings - Bluetooth tab renamed to Wireless to combine bluetooth and wifi
  (to enter passwords use physical keyboard - no on-screen-keyboard available)
- Failsave for 0% volume on startup
- Pulseaudio limit to prevent from volume > 100%
- Cleanup pulsaudio config
- Hardware setup is now optional and not auto executed on save - Select checkbox if hardware setup should be done on save
- Fixes for custom brightnes command
- OpenAuto is now using brightness values from `crankshaft_env.sh` for slider min/max/step - current value is visible on slider
- Fixes for audioinjector setup and GUI match
- Timezone is now setable without RTC
- Fixed startup state day/night if RTC is used
- For Kodi users: GUI will now show a black image while Kodi is running to prevent unwanted OpenAuto GUI sections displaying behind videos or dimmed Kodi GUI

<b>Pre5-1 | 2018-08-11-crankshaft-ng-38F2EEF.zip</b>

- Removed handling of WiFi credentials. This caused some breaks - sorry.
  Only the SSID which is configured is shown now. Setup must be done like before in `crankshaft_env.sh`
- Setup for RPi-Cam module was added

<b>Pre6 | 2018-08-17-crankshaft-ng-DF972BC.zip</b>

- Fix start mode. Start mode is now again day without rtc.
- Initial support for bluetooth - auto pairing, auto reconnect after boot,
  a2dp streaming through rpi (auto pair on first 120 secs / after this time
  you have to push the bluetooth symbol on mainscreen to make it pairable again
  Currently hfp not working - it's work in progress so please be patient...
  BT adapter must be selected in settings -> CS HW to activate the bluetooth
  related parts in system
- Generally builtin bt adapter is now disabled on new installations via dtoverlay.
- Add /boot/crankshaft/custom_brightness_command to backup/restore
- Small fixes

<b>Pre7 | 2018-08-24-crankshaft-ng-41EC137.zip</b>

- A lot of bugfixes and optimizations
- Added python serial library request #205
- EGL now respects overscan settings
- Bootup can (not must) be a bit faster now
  by reworks of usbdetect service

<b>Pre8 | 2018-08-31-crankshaft-ng-A009157.zip</b>

- Updated pulseaudio params to possible enhance soundquality
- Add /boot/crankshaft/custom/ to backup restore during flash
- Complete rework of gui:
  - full auto scaling to physical screen size
    (currently mainwindow - settings needs a rework, too)
  - New default gui as tile layout
    transparency can be controlled via slider
    Default transparency can be set in settings
  - Optionally reworked old gui style
  - Up to 8 custom buttons in tile gui (label, command and color can be defined)
    The button config files can be created via csmt.
  - New wallpaper naming:
      wallpaper.png and wallpaper-night.png are used for tile gui
      wallpaper-classic.png and wallpaper-classic-night.png are used for old style gui
      Debug wallpapers are now obsolete and replaced by gui label
- Slider for volume and a mute button added on mainscreen
- Timers are stopped while bt device is connected / restart on disconnected
- Faster day/night switching via gui
- Brightness values are no longer saved on every switch via gui - only on exit/reboot
- csmt can now control day/night state (crankshaft state day|night)
- openauto will now restart on crash

<b>Pre8-1 | 2018-09-04-crankshaft-ng-EA64959.zip</b>

Bugfix release:
- bluetooth pairing fixed
- slow gui fixed
- audio problems fixed by removing causing pulseaudio params

<b>Pre9 | 2018-09-14-crankshaft-ng-F6184EB.zip</b>
- restyled scaling settings menu
- no ignition shutdown while phone connected via cable or bluetooth (#219)
- Fix ignition shutdown - predefined state was not set correctly (#225)
- reduce logspam
- more stable restore service (not breaking on command errors)
- usb unmount service to prevent from fs errors while shutting down or rebooting
- Reworked restart behaviour for openauto - restart on fail in egl and x11 mode
- Limit restart count for some services to prevent from restart loops
- full rework to run pulseaudio as system wide service for better control
- auto soundcard setup for pulseaudio during startup
  soundcard (if only one available) will be set as default device
  params like sample rate and sample fromat is detected from hardware
  and set for pulseaudio to perfect match - no longer need for select and save
  default devices inside settings if only one card available
- cpu govenor changed to conservative which is a good match on the load situation
- rtc fixes
- Added option to set current time via gui
- Hotspot now generally available to allow android auto wifi mode (your device
  has to support parallel connection to wifi and mobile data)
- Manual start/stop of hotspot possible inside settings menu
- Connected devices list (ip's) can be updated in connect dialog
- Lot's of smaller fixes i forgot :-)

<b>Pre10 | 2018-09-21-crankshaft-ng-CA77914.zip</b>
- final fix rtc / fake-hwclock fully removed
- cleanups and remove duplicated calls inside scripts
- More failsave hotspot psk handling
- internet (eth0) in debug mode available
- replace obsolete cmdline.txt param
- some dnsmasq optimize (pixel users: please report if aa wifi is still working fine - thx!)
- added gstreamer1.0 packages
- added jpeg package

Build Highlights:
- Offline mp3 player

MP3 Features:
- Default mp3 location is CSSTORAGE/Music (Path can be set in settings)
- Subfolders are scanned and placed as albums in dropdown list
- MP3's in default folder are used in Album 1
- You can define a preselected album (folder) for system start
- During playback you can jump to next/prev track and also to next/prev album
- The player has it's own volume level (buttom volume slider
  is replaced while player is shown
  For example: Master volume of system is 90% - Player is set to 100%
  Output volume is still 90% cause players max depends on master volume.
- Currently mp3 folders are scanned on startup of openauto.
  An extended use for hotplugging usb sticks will be included in next build(s).

Note:
If you like our work support us on patreon!
https://www.patreon.com/crankshaft