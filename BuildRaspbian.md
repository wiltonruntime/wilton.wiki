Outline
-------

 - [Cross-compile on Linux x86_64](https://github.com/wilton-iot/wilton/wiki/BuildRaspbian#cross-compile-on-linux-x86_64)
 - [Compile natively on RaspberryPi](https://github.com/wilton-iot/wilton/wiki/BuildRaspbian#compile-natively-on-raspberrypi)

Cross-compile on Linux x86_64
-----------------------------

On Ubuntu 14.04 (should work on other x86_64 Linux distros in similar way):

Install dependencies:

    sudo apt-get update
    sudo apt-get install build-essential pkg-config zip cmake

Get cross-toolchain for Raspbian Stretch ARMv6 hard-float:

    git clone https://github.com/wilton-iot/arm-rpi-4.9.3-linux-gnueabihf.git

Get and setup [Java 8](https://github.com/ojdkbuild/contrib_jdk8u-ci/releases):

    export JAVA_HOME=path/to/jdk

Build:

    cd wilton
    mkdir build
    cd build
    cmake .. -DRASPBIAN_TOOLCHAIN_DIR=path/to/arm-rpi-4.9.3-linux-gnueabihf -DSTATICLIB_TOOLCHAIN=linux_armhf_gcc -DWILTON_BUILD_FLAVOUR=raspbian_stretch
    make dist


Compile natively on RaspberryPi
-------------------------------

On RaspberryPi running Raspbian Stretch:

Install dependencies:

    sudo apt-get update
    sudo apt-get install build-essential cmake pkg-config zip openjdk-8-jdk-headless zlib1g-dev libjansson-dev liblog4cplus-dev libssl-dev libcurl4-openssl-dev libasio-dev libpopt-dev libsqlite3-dev libpq-dev libsoci-dev libpng-dev libusb-1.0-0-dev libudev-dev libglib2.0-dev libjavascriptcoregtk-4.0-dev libgtk-3-dev libwebkit2gtk-4.0-dev libssh2-1-dev

Setup Java:

    export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")

Build:

    cd wilton
    mkdir build
    cd build
    cmake .. -DSTATICLIB_TOOLCHAIN=linux_armhf_gcc -DWILTON_BUILD_FLAVOUR=stretch
    make dist
