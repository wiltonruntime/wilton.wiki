Outline
-------

 - [Stretch x86_64](https://github.com/wilton-iot/wilton/wiki/BuildDebian#debian-9-stretch-x86_64)
 - [Stretch ARM-32](https://github.com/wilton-iot/wilton/wiki/BuildDebian#debian-9-stretch-arm-32)
 - [Stretch ARM-64](https://github.com/wilton-iot/wilton/wiki/BuildDebian#debian-9-stretch-arm-64)
 - [Wheezy x86_64](https://github.com/wilton-iot/wilton/wiki/BuildDebian#debian-7-wheezy-x86_64)

Debian 9 Stretch x86_64
-----------------------

Install dependencies:

    sudo apt-get update
    sudo apt-get install build-essential cmake pkg-config zip openjdk-8-jdk-headless zlib1g-dev libjansson-dev liblog4cplus-dev libssl-dev libcurl4-openssl-dev libasio-dev libpopt-dev libsqlite3-dev libpq-dev libsoci-dev libpng-dev libusb-1.0-0-dev libudev-dev libglib2.0-dev libjavascriptcoregtk-4.0-dev libgtk-3-dev libwebkit2gtk-4.0-dev libssh2-1-dev

Setup Java:

    export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")

Build:

    cd wilton
    mkdir build
    cd build
    cmake .. -DWILTON_BUILD_FLAVOUR=stretch
    make dist

Debian 9 Stretch ARM-32
-----------------------

To cross-compile for ARMv7 (armhf) on Debian Stretch `x86_64`:

Install dependencies:

    sudo dpkg --add-architecture armhf
    sudo apt-get update
    sudo apt-get install zip openjdk-8-jdk-headless g++-arm-linux-gnueabihf zlib1g-dev:armhf libjansson-dev:armhf liblog4cplus-dev:armhf libssl-dev:armhf libcurl4-openssl-dev:armhf libasio-dev libpopt-dev:armhf libsqlite3-dev:armhf libpq-dev:armhf libsoci-dev:armhf libpng-dev:armhf libusb-1.0-0-dev:armhf libudev-dev:armhf libglib2.0-dev:armhf libjavascriptcoregtk-4.0-dev:armhf libgtk-3-dev:armhf libwebkit2gtk-4.0-dev:armhf libssh2-1-dev:armhf

Setup Java:

    export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")

Build:

    cd wilton
    mkdir build
    cd build
    cmake .. -DSTATICLIB_TOOLCHAIN=linux_armhf_gcc -DWILTON_BUILD_FLAVOUR=stretch
    make dist

Debian 9 Stretch ARM-64
-----------------------

To cross-compile for ARMv8 (aarch64) on Debian Stretch `x86_64`:

Install dependencies:

    sudo dpkg --add-architecture arm64
    sudo apt-get update
    sudo apt-get install cmake zip openjdk-8-jdk-headless g++-aarch64-linux-gnu zlib1g-dev:arm64 libjansson-dev:arm64 liblog4cplus-dev:arm64 libssl-dev:arm64 libcurl4-openssl-dev:arm64 libasio-dev libpopt-dev:arm64 libsqlite3-dev:arm64 libpq-dev:arm64 libsoci-dev:arm64 libpng-dev:arm64 libusb-1.0-0-dev:arm64 libudev-dev:arm64 libglib2.0-dev:arm64 libjavascriptcoregtk-4.0-dev:arm64 libgtk-3-dev:arm64 libwebkit2gtk-4.0-dev:arm64 libssh2-1-dev:arm64

Setup Java:

    export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")

Build:

    cd wilton
    mkdir build
    cd build
    cmake .. -DSTATICLIB_TOOLCHAIN=linux_aarch64_gcc -DWILTON_BUILD_FLAVOUR=stretch
    make dist

Debian 7 Wheezy x86_64
----------------------

Install dependencies:

    sudo apt-get install build-essential pkg-config zip zlib1g-dev libjansson-dev liblog4cplus-dev libssl-dev libcurl4-openssl-dev libpopt-dev libsqlite3-dev libpq-dev libpng12-dev libusb-1.0-0-dev libudev-dev libglib2.0-dev libjavascriptcoregtk-3.0-dev libgtk-3-dev libwebkitgtk-3.0-dev libssh2-1-dev

Get and setup [Java 8](https://github.com/ojdkbuild/contrib_jdk8u-ci/releases):

    export JAVA_HOME=path/to/jdk

Get and setup CMake:

    git clone https://github.com/wilton-iot/tools_linux_cmake.git cmake
    export PATH=$PATH:path/to/cmake/bin

Build:

    cd wilton
    mkdir build
    cd build
    cmake .. -DWILTON_BUILD_FLAVOUR=wheezy
    make dist