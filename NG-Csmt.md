The Crankshaft Management Tool (csmt)

On CS-NG you have a new command via shell called 'crankshaft'

This is a central management tool to setup your system, configure it and setup hardware.

It is also used if you do some setup via settings in gui to have a central way.

Here is an overview of current (1.0.9) available commands. The tool will be continious updated if needed.

If you use it you can do it as normal pi user - no need to use it via sudo cause if needed the tool
uses it to execute commands.

Feel free to open feature issues if any problem is happening or new commands are needed to include.


Here are some samples:

'crankshaft rtc ds1307' - this will setup your ds1307 real time clock
'crankshaft hifiberry dacplus' - this will setup your hifiberry dac plus
'crankshaft gpio status' - This will list the state of configured gpio's used by CS-NG

and so on - i think it will be easy to use.

Command Overview:

display                       Handle Display
      |- on                   - Enable Display
      |- off                  - Disable Display
      |- autodetect           - Try to detect display by usb touch controller and setup
                                (this feature is not ready for use - only prepared for further versions!)
      |- forcelcd             - Force Using Original RPi Display Via DSI
      |- forcehdmi            - Force Using HDMI Connected Display

brightness                    Handle Display Backlight
         |- min               - Set Display Brightness To Min
         |- max               - Set Display Brightness To Max
         |- up                - Increase Brightness
         |- down              - Decrease Brightness
         |- save              - Save Brightness Level
         |- restore           - Restore Brightness Level
         |- set x             - Set Display Brightness to x
         |- get
              |- level        - Get Current Brightness Level
              |- location     - Get Device Brightness File Location

filesystem                    Handle Filesystem
         |- boot
               |- lock        - Re-Mount /boot As Read Only
               |- unlock      - Re-Mount /boot As Read Write
         |- system
                 |- lock      - Re-Mount / As Read Only
                 |- unlock    - Re-Mount / As Read Write

timers                        Handle Timers
     |- status                - List Current Timers
     |- start                 - Start All Timers
     |- stop                  - Stop All Timers
     |- disconnect
                 |- start     - Start Timer Disconnect
                 |- stop      - Stop Timer Disconnect
                 |- set xx    - Set Disconnect Timeout
     |- shutdown
               |- start       - Start Timer Shutdown
               |- stop        - Stop Timer Shutdown
               |- set xx      - Set Shutdown Timeout
     |- daynight xx xx        - Start hour for day and start hour for night (used to switch gui to day/night)

audio                         Handle Audio Output
    |- rpi                    - Enable default rpi audio
    |- hifiberry
               |- dac         - Hifiberry DAC RPi 1 / DAC+ Light / DAC Zero / MiniAmp
               |- dacplus     - Hifiberry DAC+ Standard / Pro / Plus
               |- digi        - Hifiberry DIGI / DIGI+
               |- amp         - Hifiberry AMP+ (Not AMP2!)
    |- audioinjector
                   |- zero    - AudioInjector DAC Zero
                   |- stereo  - AudioInjector DAC Stereo
    |- allo
          |- boss             - Allo Boss DAC
          |- piano            - Allo Piano DAC
    |- iqaudio
           |- dacplus         - IQaudIO Pi-DAC+
           |- daczero         - IQaudIO Pi-DACZero
           |- dacpro          - IQaudIO Pi-DAC PRO
           |- digiampplus     - IQaudIO Pi-DigiAMP+
           |- digiampplusauto - IQaudIO Pi-DigiAMP+ (Automute)
           |- digiplus        - IQaudIO Pi-Digi+
    |- clean                  - Remove known configured boards including rpi audio
    |- volume
            |- set x          - Set audio volume to x % (0-100)
            |- get            - Get current audio volume in %
            |- up             - Increase audio volume by 5%
            |- down           - Decrease audio volume by 5%
            |- save           - Save current audio volumes
            |- restore        - Restore saved audio volumes
    |- alsastate
               |- save        - Save current alsa state
               |- restore     - Restore saved alsa state

settings                      Handle Openauto Settings
       |- save                - Save Openauto.ini
       |- retore              - Restore Openauto.ini

services                      Handle Systemd Services
       |- reset               - Re-Init Default Boot State Of Services
       |- status              - List State Of Crankshaft Services
       |- failed              - List failed services

rtc                           Handle Real Time Clock
  |- abx80x
  |- ds1307
  |- ds1339
  |- mcp7940x
  |- mcp7941x
  |- ds3231                   - Type of RTC
  |- pcf2127
  |- pcf8523
  |- pcf8563
  |- sync                     - Sync timeserver to system time to rtc
  |- status                   - Show current status of clock's
  |- disable

reset                         Handle Resets
    |- config.txt             - Reset config.txt to defaults - Danger!!!
                                Custom settings will be dropped but script tries
                                to safe custom display and power settings:
                                - hdmi_group=
                                - hdmi_mode=
                                - hdmi_cvt=
                                - hdmi_drive=
                                - hdmi_force_hotplug=
                                - config_hdmi_boost=
                                - current_limit_override=
                                - max_usb_current=
                                - avoid_warnings=

rpicam                        Handle Updates
     |- enable                - Enable rpi camera module
     |- disable               - Disable rpi camera module

resize                        Resize root partition and filesystem on sdcard

usb                           Handle USB drives
  |- list                     - List available usb mass storage drives
  |- mount x                  - Mount 1st partition from given device (sda,sdb,sdc,...)
  |- umount                   - Unmount mounted usb drive
  |- identify                 - Give us id's, manufacturer & model of connected usb devices

gpio                          GPIO relted stuff
  |- status                   - List current state of cs related gpio pins
  |- all                      - List current state of all gpio pins
  |- help                     - Show infos about the system / pin layout

hotspot                       Hotspot related stuff
  |- status                   - List connected clients

syslog                        Show os syslog

update                        Handle Updates
     |- udev                  - Check And Update udev Rules For Device Detection
     |- csmt                  - Check And Update Crankshaft Management Tool

debuglog                      Create debug log for support requests

version                       Show Vesion Of CSMT
