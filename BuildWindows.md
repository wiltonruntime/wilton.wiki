Get sources and build tools:

    git clone https://github.com/wilton-iot/wilton.git
    cd wilton
    git submodule update --init

Install dependencies:

 - [Visual Studio 2013 Update 5 Express for Windows Desktop](https://www.visualstudio.com/en-us/news/releasenotes/vs2013-update5-vs)
([direct ISO link](https://go.microsoft.com/fwlink/?LinkId=532499&type=ISO))
 - [Windows Driver Kit Version 7.1.0](https://www.microsoft.com/en-us/download/details.aspx?id=11800)
 - [CMake](https://cmake.org/download/)
 - [OpenJDK 8](https://github.com/ojdkbuild/ojdkbuild#downloads-for-windows-x86_64).

Prepare environment:

    cd wilton
    resources\scripts\windows-tools.bat
    mkdir build
    cd build
    
Build for `x86_64`:

    cmake .. -G "Visual Studio 12 2013 Win64"
    cmake --build . --config Release --target installer
    
Build for `x86` (compatible with Windows XP):

    cmake .. -G "Visual Studio 12 2013" -T v120_xp
    cmake --build . --config Release --target installer
