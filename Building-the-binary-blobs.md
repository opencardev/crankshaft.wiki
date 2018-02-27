This is very messy, I hope to clean up this one day, but this is my notes for building the binary blobs. I just paste here everything I did to build the software, especially the OpenGL ES2-enabled Qt5.




```

- http://www.florisdriessen.nl/electronics/getting-qt5-with-opengl-es-20-support-on-raspberry-pi/
- http://www.tal.org/tutorials/building_qt_5_for_raspberrypi_jessie
- sudo apt-get build-dep qt5-default (do not need this, only if you build with X11)
- sudo apt update; sudo apt install  apt-get install build-essential libfontconfig1-dev libdbus-1-dev libfreetype6-dev libicu-dev libsqlite3-dev libssl-dev libjpeg9-dev libglib2.0-dev  bluez libbluetooth-dev   libasound2-dev pulseaudio libpulse-dev libgstreamer0.10-dev libgstreamer-plugins-base1.0-dev 
- sudo apt clean 
- wget https://download.qt.io/official_releases/qt/5.10/5.10.1/single/qt-everywhere-src-5.10.1.tar.xz
- extract
- pi@elsa:~ $ mkdir build; pi@elsa:~ $ cd build/
- rpi-update
- ../qt-everywhere-src-5.10.1/configure -v -opengl es2 -device linux-rasp-pi-g++ -device-option CROSS_COMPILE=/usr/bin/ -opensource -confirm-license -optimized-qmake -reduce-exports -release -nomake examples -no-compile-examples -skip qtwayland -skip qtwebengine -release -ssl -evdev -make libs -prefix /usr/local/qt5 -sysroot / -recheck | tee output
make -j8 (wait a day for it to cross compile)
sudo make install

```




```

mkdir code
cd code
sudo apt install git cmake libprotobuf-dev libboost-dev libboost-system-dev libboost-log-dev libboost-test-dev libusb-dev libusb-1.0-0-dev protobuf-compiler protobuf-c-compiler
git clone https://github.com/f1xpl/aasdk.git
mkdir aasdk-build
cd  aasdk-build
cmake ../aasdk
cd ..
git clone https://github.com/f1xpl/openauto.git
cd /opt/vc/src/hello_pi/libs/ilclient
make
cd /home/pi/code
mkdir openauto-build/
cmake -DCMAKE_BUILD_TYPE=Release -DRPI3_BUILD=TRUE -DAASDK_INCLUDE_DIRS="/home/pi/code/aasdk/include" -DAASDK_LIBRARIES="/home/pi/code/aasdk/lib/libaasdk.so" -DAASDK_PROTO_INCLUDE_DIRS="/home/pi/code/aasdk-build" -DAASDK_PROTO_LIBRARIES="/home/pi/code/aasdk/lib/libaasdk_proto.a"  ../openauto

```