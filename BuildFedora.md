On Fedora 32+:

Install dependencies:

    sudo dnf install cmake gcc gcc-c++ git java-1.8.0-openjdk-devel make pkgconfig zip asio-devel glib2-devel gtk3-devel jansson-devel libgit2-devel libjpeg-turbo-devel libpng-devel log4cplus-devel openssl-devel popt-devel postgresql-devel soci-devel soci-postgresql-devel soci-sqlite3-devel sqlite-devel systemd-devel systemd-devel webkitgtk4-devel webkitgtk4-jsc-devel zlib-devel

Setup Java:

    export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")

Build:

    cd wilton
    mkdir build
    cd build
    cmake .. -DWILTON_BUILD_FLAVOUR=fedora
    make dist
    ./wilton_<version>/bin/wilton -v