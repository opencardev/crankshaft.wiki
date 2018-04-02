I try to declare what I want from this project, for the near future.

- Well-thought introduction of features.
- Support as many phones as it can.
- Be stable and practical to use.
- Usability as a temporary tradeoff for ideology when there are no viable alternative choices. \
  For example, some may want to see free VC4 drivers, but OMX player and EGL2.0 works right now.
- Finally, the project is a social experiment of the author instead of being a venture capital: \
  A form of expression in individual creativity, digital freedom, and sense of belonging.

Things that are planned in the future, but not considered high priority right now:

- Custom touchscreens/screen sizes.
- Ham radio/Software-defined radio.
- OBD-II.
- Bluetooth integration - [Bluetooth workaround works for most phones right now](https://github.com/htruong/crankshaft/wiki/Using-your-Bluetooth-stereo).
- Custom boards other than the Pi.

What it will not likely be:

- A replacement for the car stereo in your dash.
- A retropie/kodi/xbmc system.
- A backup cam.
- A dash cam.
- A standalone Media/music player. If you want something like that, have a look at [this project](https://github.com/viktorgino/headunit-desktop).
- Have it run on an Android tablet. If you want something that runs on a tablet, use [this project](https://play.google.com/store/apps/details?id=gb.xxy.hr&hl=en).
- A central controller for your car. You would have to fork to make your own project (and I'm totally happy to see/support any effort with what I know).
- A money printer for the author.


Development roadmap
--

There will be pre-alpha versions, 2 alpha versions, 2 beta versions, 2 release-candidate version leading to 1.0. Goals of each version are laid out as follows:

- The pre-alpha versions will have version numbers 0.1->0.4. Functionality, performance, and compatibility are not guaranteed in these versions, even with recommended hardware.

- The alpha versions will have version numbers 0.5->0.6. Functionality and compatibility are mostly good in these versions with recommended hardware.

- Beta versions will have version numbers 0.7->0.8. Beta versions will guarantee functionality and compatibility and upgradability. It will also offer a full reproducible build environment.

- Release-candidates will have version number 0.9. We will stop integrating new features to perfect remaining bugs, and hopefully offers some ability for the packages to be installed as a standalone on a vanilla Raspbian environment.

- Release 1.0 will hopefully be regarded as a stable version that we can offer to anyone with a reasonable expectation of functionality and compatibility.
