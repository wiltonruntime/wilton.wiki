On Linux `x86_64`:

Get sources and build tools:

    git clone https://github.com/wilton-iot/wilton.git
    cd wilton
    git submodule update --init

Get and setup [Java 8](https://github.com/ojdkbuild/contrib_jdk8u-ci/releases):

    export JAVA_HOME=path/to/jdk
    export PATH=$PATH:$JAVA_HOME/bin

Get and setup Android tools:

    git clone --recursive https://github.com/wilton-iot/android-tools-ci-repo.git andoid-tools
    export WILTON_ANDROID_TOOLS=path/to/android-tools

Build:

    cd wilton
    mkdir build
    cd build
    cmake .. -DSTATICLIB_TOOLCHAIN=android_armeabi_gcc
    make android_apk

Resulting APK can be tested in VirtualBox using [Android x86](http://www.android-x86.org/) image with [native bridge](https://stackoverflow.com/a/13005569/314015) enabled.
