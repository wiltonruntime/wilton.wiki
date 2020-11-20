Outline
-------

 - [Buster](https://github.com/wiltonruntime/wilton/wiki/BuildDebian#debian-9-stretch-x86_64)

Debian 10 Buster
----------------

Install dependencies:

    sudo apt install build-essential cmake openjdk-11-jdk-headless pkg-config zip libasio-dev libcurl4-openssl-dev libgit2-dev libglib2.0-dev libgtk-3-dev libhpdf-dev libjansson-dev libjavascriptcoregtk-4.0-dev libjpeg62-turbo-dev liblog4cplus-dev libpng-dev libpopt-dev libpq-dev libsoci-dev libsqlite3-dev libssh2-1-dev libssl-dev libsystemd-dev libwebkit2gtk-4.0-dev zlib1g-dev

Setup Java:

    export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")

Build:

    cd wilton
    mkdir build
    cd build
    cmake .. -DWILTON_BUILD_FLAVOUR=ubuntu
    make dist
    ./wilton_<version>/bin/wilton -v
