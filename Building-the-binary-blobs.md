Building Qt 5 with Open GL ES
--

This is very messy, I hope to clean up this one day, but this is my notes for building the binary blobs. I just paste here everything I did to build the software, especially the OpenGL ES2-enabled Qt5.




```

- http://www.florisdriessen.nl/electronics/getting-qt5-with-opengl-es-20-support-on-raspberry-pi/
- http://www.tal.org/tutorials/building_qt_5_for_raspberrypi_jessie
- sudo apt update
- sudo apt install build-essential libfontconfig1-dev libdbus-1-dev libfreetype6-dev libicu-dev libsqlite3-dev libssl-dev libjpeg9-dev libglib2.0-dev  bluez libbluetooth-dev   libasound2-dev libgstreamer0.10-dev libgstreamer-plugins-base1.0-dev  libxkbcommon-dev libwayland-dev  libasound2-dev libgstreamer0.10-dev libgstreamer-plugins-base0.10-dev build-essential libfontconfig1-dev libdbus-1-dev libfreetype6-dev libicu-dev libinput-dev libxkbcommon-dev libsqlite3-dev  libglib2.0-dev libraspberrypi-dev libxcb1-dev libfontconfig1-dev libfreetype6-dev libx11-dev libxext-dev libxfixes-dev libxi-dev libxrender-dev libxcb1-dev libx11-xcb-dev libxcb-glx0-dev libts-dev pulseaudio libpulse-dev librtaudio5a librtaudio-dev
- sudo apt clean 
- wget https://download.qt.io/official_releases/qt/5.10/5.10.1/single/qt-everywhere-src-5.10.1.tar.xz
- extract
- pi@elsa:~ $ mkdir build; pi@elsa:~ $ cd build/
- rpi-update
- ../qt-everywhere-src-5.10.1/configure \
-v -opengl es2 -eglfs -no-gtk -device linux-rasp-pi-g++ -device-option CROSS_COMPILE=/usr/bin/ -opensource -confirm-license -optimized-qmake -reduce-exports -release -prefix /usr/local/qt5 -sysroot / -fontconfig -glib -recheck -evdev -ssl -qt-xcb -make libs -nomake examples -no-compile-examples -nomake tests -skip qt3d -skip qtandroidextras -skip qtcanvas3d -skip qtcharts -skip qtdatavis3d -skip qtdoc -skip qtgamepad -skip qtlocation -skip qtmacextras -skip qtpurchasing -skip qtscript -skip qtscxml -skip qtspeech -skip qtsvg -skip qttools -skip qttranslations -skip qtwebchannel -skip qtwebengine -skip qtwebsockets -skip qtwebview -skip qtwinextras -skip qtxmlpatterns -no-feature-textodfwriter -no-feature-dom -no-feature-calendarwidget -no-feature-printpreviewwidget -no-feature-keysequenceedit -no-feature-colordialog -no-feature-printpreviewdialog -no-feature-wizard -no-feature-datawidgetmapper -no-feature-imageformat_ppm -no-feature-imageformat_xbm -no-feature-image_heuristic_mask -no-feature-cups -no-feature-paint_debug -no-feature-translation -no-feature-ftp -no-feature-socks5 -no-feature-bearermanagement -no-feature-fscompleter -no-feature-desktopservices -no-feature-mimetype -no-feature-undocommand -no-feature-undostack -no-feature-undogroup -no-feature-undoview -no-feature-statemachine

- make -j8 (wait 6 hours for it to cross compile)
- sudo make install
- tar it: tar -cvf libQt5_OpenGLES2.tar.xz /usr/local/qt5

```

Make sure you see this

```

Building on: linux-g++ (arm, CPU features: <none>)
Building for: devices/linux-rasp-pi2-g++ (arm, CPU features: neon)
Configuration: cross_compile use_gold_linker enable_new_dtags largefile neon precompile_header shared rpath release c++11 c++14 c++1z concurrent dbus reduce_exports release_tools stl
Build options:
  Mode ................................... release; optimized tools <---
  Optimize release build for size ........ no
  Building shared libraries .............. yes
  Using C++ standard ..................... C++1z
  Using ccache ........................... no
  Using gold linker ...................... yes
  Using new DTAGS ........................ yes
  Using precompiled headers .............. yes
  Using LTCG ............................. no
  Target compiler supports:
    NEON ................................. yes <---
  Build parts ............................ libs

Qt Gui:
  OpenGL:
    Desktop OpenGL ....................... no
    OpenGL ES 2.0 ........................ yes <---
    OpenGL ES 3.0 ........................ no
    OpenGL ES 3.1 ........................ no
    OpenGL ES 3.2 ........................ no
  Vulkan ................................. no
  Session Management ..................... yes

Features used by QPA backends:
  evdev .................................. yes <---
  libinput ............................... yes <---
  INTEGRITY HID .......................... no
  mtdev .................................. no
  tslib .................................. no
  xkbcommon-evdev ........................ yes <---

QPA backends:
  DirectFB ............................... no
  EGLFS .................................. yes <---
  EGLFS details:
    EGLFS OpenWFD ........................ no
    EGLFS i.Mx6 .......................... no
    EGLFS i.Mx6 Wayland .................. no
    EGLFS RCAR ........................... no
    EGLFS EGLDevice ...................... no
    EGLFS GBM ............................ no
    EGLFS Mali ........................... no
    EGLFS Raspberry Pi ................... yes <---
    EGL on X11 ........................... no
  LinuxFB ................................ yes
  VNC .................................... yes <---
  Mir client ............................. no
  X11:
    Using system-provided XCB libraries .. no
    EGL on X11 ........................... no
    Xinput2 .............................. yes <---
    XCB XKB .............................. yes <---
    XLib ................................. yes <---
    XCB render ........................... yes <---
    XCB GLX .............................. yes <---
    XCB Xlib ............................. yes <---
    Using system-provided xkbcommon ...... no
    Native painting (experimental) ....... yes <---

Qt Wayland Drivers:
  EGL .................................... no
  Raspberry Pi ........................... yes <---
  XComposite EGL ......................... no
  XComposite GLX ......................... no
  DRM EGL ................................ no
  libhybris EGL .......................... no
Qt Wayland Client ........................ yes <---
Qt Wayland Compositor .................... yes <---

Qt Multimedia:
  ALSA ................................... yes <---
  GStreamer 1.0 .......................... yes <---
  GStreamer 0.10 ......................... no
  Video for Linux ........................ yes <---
  OpenAL ................................. no
  PulseAudio ............................. yes <---
  Resource Policy (libresourceqt5) ....... no
  Windows Audio Services ................. no
  DirectShow ............................. no
  Windows Media Foundation ............... no

```


Building OpenAuto
--

Note: You should build aasdk and OpenAuto on your Pi. For some reason cross compiling will cause performance issues. Refer to this if you have difficulties: https://github.com/novaspirit/androidauto_rpi_install/blob/master/install.sh (You don't need the first line of apt-get stuff, use the apt-get I suggested down here.)

```

mkdir code
cd code
sudo apt install git cmake libprotobuf-dev libboost-dev libboost-system-dev libboost-log-dev libboost-test-dev libusb-dev libusb-1.0-0-dev protobuf-compiler protobuf-c-compiler
git clone https://github.com/f1xpl/aasdk.git
mkdir aasdk-build
cd  aasdk-build
cmake ../aasdk
cd ..
git clone https://github.com/htruong/openauto
cd /opt/vc/src/hello_pi/libs/ilclient
make
cd /home/pi/code
mkdir openauto-build/
cmake -DCMAKE_BUILD_TYPE=Release -DRPI3_BUILD=TRUE -DAASDK_INCLUDE_DIRS="/home/pi/code/aasdk/include" -DAASDK_LIBRARIES="/home/pi/code/aasdk/lib/libaasdk.so" -DAASDK_PROTO_INCLUDE_DIRS="/home/pi/code/aasdk-build" -DAASDK_PROTO_LIBRARIES="/home/pi/code/aasdk/lib/libaasdk_proto.a"  ../openauto

```

Note: The forked crankshaft OpenAuto is here: https://github.com/htruong/openauto - My philosophy is to put what I enhanced back to the upstream as much as possible. However, as f1xpl and I may not have the same needs, our copy of OpenAuto might have some minor divergences.