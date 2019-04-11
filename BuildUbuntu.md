Outline
-------

 - [18.04 Bionic Beaver](https://github.com/wilton-iot/wilton/wiki/BuildUbuntu#ubuntu-1804-bionic-beaver)
 - [16.04 Xenial Xerus](https://github.com/wilton-iot/wilton/wiki/BuildUbuntu#ubuntu-1604-xenial-xerus)
 - [14.04 Trusty Tahr](https://github.com/wilton-iot/wilton/wiki/BuildUbuntu#ubuntu-1404-trusty-tahr)

Ubuntu 18.04 Bionic Beaver
--------------------------

Install dependencies:

    sudo apt install build-essential cmake pkg-config zip openjdk-8-jdk-headless zlib1g-dev libjansson-dev liblog4cplus-dev libssl-dev libcurl4-openssl-dev libasio-dev libpopt-dev libsqlite3-dev libpq-dev libsoci-dev libpng-dev libhpdf-dev libusb-1.0-0-dev libudev-dev libglib2.0-dev libjavascriptcoregtk-4.0-dev libgtk-3-dev libwebkit2gtk-4.0-dev libssh2-1-dev

Setup Java:

    export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")

Build:

    cd wilton
    mkdir build
    cd build
    cmake .. -DWILTON_BUILD_FLAVOUR=bionic
    make dist

Ubuntu 16.04 Xenial Xerus
-------------------------

Use build steps from the recipe for [Debian Stretch](https://github.com/wilton-iot/wilton/wiki/BuildDebian#debian-9-stretch-x86_64).

Ubuntu 14.04 Trusty Tahr
------------------------

Use build steps from the recipe for [Debian Wheezy](https://github.com/wilton-iot/wilton/wiki/BuildDebian#debian-7-wheezy-x86_64).
