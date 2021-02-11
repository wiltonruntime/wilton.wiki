Install dependencies:

 - Visual Studio 2013 Update 5 Express for Windows Desktop
([direct ISO link](https://go.microsoft.com/fwlink/?LinkId=532499&type=ISO))
 - [CMake](https://cmake.org/download/)

Get additional build tools:

    git clone --recursive https://github.com/wiltonruntime/windows_build_tools.git

Prepare environment:

    path\to\windows_build_tools\env.bat
    cd wilton
    mkdir build
    cd build
    
Build for `x86_64`:

    cmake .. -G "Visual Studio 12 2013 Win64"
    cmake --build . --config Release --target installer
    
Build for `x86` (compatible with Windows XP):

    cmake .. -G "Visual Studio 12 2013" -T v120_xp
    cmake --build . --config Release --target installer
