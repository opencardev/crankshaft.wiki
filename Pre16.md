2018-12-xx-crankshaft-ng-xxxxxxx.zip

Boot

    - Safety warning dialog now disappears after 5 seconds
    - Enabled optional custom splash screen images
    - Fixed a bug where splash screen was exiting early

Wireless

    - Optimised Bluetooth scripts
    - Permanently disabled WiFi power management (wlan0 interface)
    - WiFi country setup now available in Settings
    - Fixed an app failure (crash) issue with Android Auto over WiFi

Audio

    - Reverted PulseAudio echo stuff causing partially broken audio
    - Improved the media player's current track label

Dependencies

    - Updated QT to version 5.11.3

Performance

    - Optimized some OpenAuto code
    - Optimized, extended logging

Settings

    - Option to enable a cursor is now available (on the General tab)

Defaults

    - Overheating shutdown limit of 75°C applied via the watchdog service
    - I2C bus is now enabled by default, if needed
    - Keep system in rw mode during some reconfiguration / restoration processes

- Move eq background to external (allow custom background)
- Day/Night by RTC can now be disabled (only show time)
