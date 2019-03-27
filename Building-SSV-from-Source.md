So you've decided to build Stellaris Stat Viewer from source (be it voluntarily, or because you're using a platform I do not currently supply binaries for). For reference, **64-bit Windows** can check the Releases page, and **Ubuntu 18.04 x64** users can grab the latest "nightly" from [the CI server](https://ci.appveyor.com/project/ArdiMaster/stellaris-stat-viewer). So this just leaves the following folks to follow this guide:

* macOS
* other Linux distributions
* those who wish to take it upon themselves to partake in the development of SSV.

Still here? Great. Here's what you'll need:

* the source code
* a C++11 compiler
* CMake (Version 3.0.2 or higher)
* Qt (tested with 5.9.5, 5.11.3, 5.12.2)

# Windows Instructions
This should work for Windows 7 or higher, but I only have a Windows 10 system and as such could only test on that.

## Installing prerequisites
For compilers, you essentially have four choices: MSVC&nbsp;/ Visual Studio (recommended and tested), mingw-gcc, LLVM&nbsp;/ clang, and the Intel compiler. This guide will be written for MSVC, because if you're using any of the others, you probably already know what you are doing.

0. Get the source code. This can be achieved by either cloning the git repository (`git clone https://github.com/ArdiMaster/stellaris-stat-viewer.git`), or by downloading the sources as a `.zip` file by visiting the repo's [home page](https://github.com/ArdiMaster/stellaris-stat-viewer) and clicking the large green "Clone or download" button, then choosing "Download ZIP".
1. Install Visual Studio 2017. You can download it [here](https://visualstudio.microsoft.com/de/downloads/). You probably want the "Community" edition. (No, *not* Visual Studio Code, that is something else entirely). When installing, be sure to select the "Desktop Development with C++" option. (Or whatever it's called in English. Just select the thing with "C++" and "Desktop" in the name.) Also check "Visual C++-Tools for CMake" on the "Individual Components" page.
2. Install Qt. You can download it [here](https://www.qt.io/download). Scroll down, then click the "Go Open Source" button. When selecting components, be sure to not select any "Preview" versions. Instead go down to "Qt" and check "MSVC 2017 64-bit" under the Qt version ou want to use (probably the most recent one). Feel free to check anything else you feel like playing around with.

Note: Qt does not appear to provide a 32-bit Visual Studio 2017 build. You may need to resort to MinGW or Visual Studio 2015 if you wish to build on 32-bit Windows. (Come on, it's 2019. Who even still uses a 32-bit system?)

## Building
If you just want to build and run the current development version of SSV:

1. Open a Visual Studio command prompt: seach the start menu for "Native Tools Command Prompt" and launch the version that corresponds to your architecture (i.e. "x64" on a 64-bit system).
2. Navigate to where you cloned the repository&nbsp;/ extracted the source code ZIP: `cd C:\Users\You\Documents\Development\stellaris-stat-viewer`
3. Create a new directory for CMake to do its thing in, and switch into that.
3. Run CMake. Be sure to give it the path to where you installed Qt: `cmake -DCMAKE_PREFIX_PATH="C:/path/to/Qt/5.12.2/msvc2017_64" -G "NMake Makefiles" ..`
4. Run NMake: `nmake`
5. There should now be a `stellaris_stat_viewer.exe` in the directory you ran NMake in.

(WIP)

# macOS

# Linux