Outline
-------

 - [CentOS 7](https://github.com/wiltonruntime/wilton/wiki/BuildCentOS#centos-7)
 - [CentOS 8](https://github.com/wiltonruntime/wilton/wiki/BuildCentOS#centos-8)

CentOS 7
--------

Enable [EPEL repository](https://fedoraproject.org/wiki/EPEL):

    sudo yum install epel-release
    sudo yum update

Install tools and dependencies:

    sudo yum install cmake gcc gcc-c++ git java-1.8.0-openjdk-devel make pkgconfig zip asio-devel glib2-devel gtk3-devel jansson-devel libgit2-devel libjpeg-turbo-devel libpng-devel log4cplus-devel openssl-devel popt-devel postgresql-devel soci-devel soci-postgresql-devel soci-sqlite3-devel sqlite-devel systemd-devel systemd-devel webkitgtk4-devel webkitgtk4-jsc-devel zlib-devel

Setup Java:

    export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")

Build:

    cd wilton
    mkdir build
    cd build
    cmake .. -DWILTON_BUILD_FLAVOUR=el7
    make dist
    ./wilton_<version>/bin/wilton -v

CentOS 8
--------

Enable [EPEL repository](https://fedoraproject.org/wiki/EPEL), [PowerTools repository](https://wiki.centos.org/FAQ/CentOS8#Where_is_the_CentOS_8_codeready-developer_equivalent_repo.3F) and [wilton/asio COPR repository](https://copr.fedorainfracloud.org/coprs/wilton/asio/):

    sudo yum update
    sudo yum install dnf-plugins-core
    sudo yum copr enable wilton/asio
    sudo yum install epel-release
    sudo yum config-manager --set-enabled PowerTools
    sudo yum update

Install tools and dependencies:

    sudo yum install cmake gcc gcc-c++ git java-1.8.0-openjdk-devel make pkgconfig zip asio-devel curl-devel glib2-devel gtk3-devel jansson-devel libgit2-devel libharu-devel libjpeg-turbo-devel libpng-devel log4cplus-devel openssl-devel popt-devel postgresql-devel soci-devel soci-postgresql-devel soci-sqlite3-devel sqlite-devel systemd-devel systemd-devel webkitgtk4-devel webkitgtk4-jsc-devel zlib-devel

Setup Java:

    export JAVA_HOME=$(readlink -f /usr/bin/javac | sed "s:/bin/javac::")

Build:

    cd wilton
    mkdir build
    cd build
    cmake .. -DWILTON_BUILD_FLAVOUR=el8
    make dist
    ./wilton_<version>/bin/wilton -v