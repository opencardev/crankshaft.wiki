Starting with the Pre9 version, a Crankshaft head unit can receive the Android Auto _projection_ from your phone over WiFi, instead of a USB cable, by acting as a WiFi hotspot.

Unlike earlier Crankshaft versions, hotspot mode is now generally available and can be enabled in settings, becoming active after a reboot.

The start/stop buttons will only work if hotspot is enabled but primarily they are for testing.

## How to configure Android Auto over WiFi?

1. Uncomment the `#hotspot_psk=` line in `/boot/crankshaft/crankshaft_env.sh` and append your chosen password 
1. In Crankshaft, Settings, `BT / WiFI`, tick `Enabled` within the `Hotspot` section
1. Tap Save
1. Reboot Crankshaft
1. Connect your phone to the `CRANKSHAFT-NG` (Crankshaft's hotspot SSID) network
1. Make sure your phone allows mobile data to be active while WiFi is on
1. Launch Android Auto on your phone
1. [Enable Android Auto developer mode](/opencardev/crankshaft/wiki/Enabling-Android-Auto-developer-mode)
1. Delete all known cars via **&#9776;** hamburger menu -> Settings -> Connected cars -> overflow menu dots -> **Forget all cars** (once-off requirement)
1. In Android Auto, open **&#9776;** hamburger menu -> Settings -> Info -> overflow menu dots -> Start head unit server
![](https://4.bp.blogspot.com/-lEauwzpYdwo/Vd4EYrlUhaI/AAAAAAAAB-w/2hVw-IQcJIY/s1600/image01.png)
1. In Crankshaft, push the WiFi button - you will get the dialog to connect
1. Push update to get a list of connected clients
1. Select a client and connect - that's it

If it works, be happy. If not, there's nothing we can do, currently.

## How to activate WiFi and Mobile Data at the same time?

### Samsung (S8): 

Enable "Developer Options" > "Networking" > "Keep Mobile data turned on" > ON

![Samsung Photo](https://i.imgur.com/tQtqFiC.png)

### ASUS Zenfone 2

(AFAIK, no special setting required)

- Toggle `WiFi`
- Toggle `Mobile data`