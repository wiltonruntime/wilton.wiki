Install Xcode, Xcode Command Line Tools and Java 8.

Install build tools and dependencies:

    brew install cmake pkg-config

Install Java 8 and setup `JAVA_HOME`:

    export JAVA_HOME=$(/usr/libexec/java_home)

Build:

    cd wilton
    mkdir build
    cd build
    cmake ..
    make dist