Outline
-------

 - [CentOS 7](https://github.com/wilton-iot/wilton/wiki/BuildCentOS#centos-7)

CentOS 7
--------

Enable [EPEL repository](https://fedoraproject.org/wiki/EPEL):

    sudo yum install epel-release

Install dependencies:

    sudo yum install gcc-c++ make cmake pkgconfig zip java-1.8.0-openjdk-devel zlib-devel jansson-devel log4cplus-devel openssl-devel asio-devel popt-devel sqlite-devel postgresql-devel soci-devel soci-sqlite3-devel soci-postgresql-devel libpng-devel systemd-devel libusbx-devel webkitgtk4-jsc-devel glib2-devel gtk3-devel webkitgtk4-devel libssh2-devel libgit2-devel

Setup Java:

    export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")

Build:

    cd wilton
    mkdir build
    cd build
    cmake .. -DWILTON_BUILD_FLAVOUR=el7
    make dist