On Fedora 27+:

Install dependencies:

    sudo dnf install gcc-c++ make cmake pkg-config zip java-1.8.0-openjdk-devel zlib-devel jansson-devel log4cplus-devel openssl-devel curl-devel asio-devel popt-devel sqlite-devel postgresql-devel soci-devel soci-sqlite3-devel soci-postgresql-devel libpng-devel libjpeg-turbo-devel libharu-devel systemd-devel webkitgtk4-jsc-devel glib2-devel gtk3-devel webkitgtk4-devel libssh2-devel libgit2-devel

Setup Java:

    export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")

Build:

    cd wilton
    mkdir build
    cd build
    cmake .. -DWILTON_BUILD_FLAVOUR=fedora
    make dist