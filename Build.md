Building FastoNoSQL
==================

Clone sources:
-------------
`git clone https://github.com/fastogt/fastonosql`<br>
`cd fastonosql`<br>
`git submodule update --init --recursive`<br>

Install FastoGT python scripts:
-------------
`git clone https://github.com/fastogt/pyfastogt`<br>
`cd pyfastogt`<br>
`python3 setup.py install`<br>

Windows
-------------
**Enviroment**<br>
install msys2 http://msys2.github.io <br>
in mingw64 console install next packages:<br>
`pacman -S base-devel git mingw-w64-x86_64-toolchain mingw-w64-x86_64-gcc mingw-w64-x86_64-cmake mingw-w64-x86_64-openssl mingw-w64-x86_64-qt5 mingw-w64-x86_64-ninja`<br>

**External libraries**<br>
From build folder execute next:<br>
`python3 build_env.py`

**FastoNoSQL**<br>
From build folder execute next:<br>
`python3 build.py ..`<br>

Linux
-------------
**Enviroment** <br>
Debian based systems: <br>
`apt-get install build-essential mesa-common-dev libgl1-mesa-dev cmake libssl-dev qtbase5-dev qttools5-dev ninja-build`<br>
Red Hat based systems: <br>
`yum groupinstall "C Development Tools and Libraries" mesa-libGL-devel cmake qt5-qtbase-devel ninja`<br>

**External libraries**<br>
From build folder execute next:<br>
`python3 build_env.py`<br>

**FastoNoSQL**<br>
From build folder execute next:<br>
`python3 build.py ..`

FreeBSD
-------------
**Enviroment** <br>
`/usr/ports/devel/clang/ && make install clean`<br>
`/usr/ports/devel/cmake/ && make install clean`<br>
`/usr/ports/devel/openssl/ && make install clean`<br>
`/usr/ports/devel/qt5/ && make install clean`<br>
`/usr/ports/devel/ninja/ && make install clean`<br>

**External libraries**<br>
From build folder execute next:<br>
`python build_env.py`<br>

**FastoNoSQL**<br>
From build folder execute next:<br>
`python3 build.py ..`

MacOS X
-------------
**Enviroment** <br>
Install MacPorts https://www.macports.org/<br>
`port install openssl cmake ninja`<br>
[Build Qt for MacOSX](http://doc.qt.io/qt-5/osx.html)<br>

**External libraries**<br>
From build folder execute next:<br>
`python3 build_env.py`<br>

**FastoNoSQL**<br>
From build folder execute next:<br>
`python3 build.py ..`

Android
-------------
**Enviroment** <br>
`export JAVA_HOME=/usr/lib/jvm/java-6-jdk`<br>
`export ANDROID_SDK_ROOT=/opt/android-sdk`
`export ANDROID_API_VERSION=android-18`
`export PATH=${JAVA_HOME}/bin:$PATH`<br>

*Openssl* <br>
`CC=/opt/android-ndk/toolchains/arm-linux-androideabi-4.9/prebuilt/linux-x86_64/bin/arm-linux-androideabi-gcc ./Configure android-armv7 --prefix=/opt/android-ndk/platforms/android-9/arch-arm/usr`
`ANDROID_DEV=/opt/android-ndk/platforms/android-9/arch-arm/usr `<br>
`make install`<br>
[Build Qt for Android](http://wiki.qt.io/Android)<br>

**External libraries**<br>
From build folder execute next:<br>
`python3 build_env.py`<br>

**FastoNoSQL**<br>
From build folder execute next:<br>
`python3 build.py .. android 32 make`