Install Xcode, Xcode Command Line Tools and Java 8.

Install build tools and dependencies:

    brew install cmake pkg-config

Setup environment:

    export JAVA_HOME=path/to/jdk
    export PATH=$PATH:$JAVA_HOME/bin

Build:

    cd wilton
    mkdir build
    cd build
    cmake ..
    make dist