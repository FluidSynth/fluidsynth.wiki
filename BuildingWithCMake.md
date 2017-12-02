# Building FluidSynth with CMake

## What is CMake?

CMake is a cross platform build system, that can be used to replace the old auto-tools, providing a nice building environment and advanced features. Some of these features are: 

  * Out of sources build: CMake allows you to build your software into a directory different to the source tree. You can safely delete the build directory and all its contents once you are done. 
  * Multiple generators: classic makefiles can be generated for Unix and MinGW, but also Visual Studio, XCode and Eclipse CDT projects among other types. 
  * Graphic front-ends for configuration and build options. 

More information and documentation is available at the [CMake project site](http://www.cmake.org)

CMake is free software. You can get the [sources and pre-compiled packages](http://www.cmake.org/cmake/resources/software.html) for Linux and other systems. 

You need CMake 3.0.2 or later to build FluidSynth. 

## Requirements

  * A C compiler. [GCC](http://gcc.gnu.org/) is the primary compiler, including the [MinGW](http://mingw.org) port for Windows, and the [Apple port](http://developer.apple.com/tools/gcc_overview.html) for Mac OSX. MS Visual C is also supported. 
  * make, gmake, nmake, or an IDE as [MS VisualStudio Express](http://www.microsoft.com/express/), [Eclipse CDT](http://www.eclipse.org/cdt/), [Xcode](http://developer.apple.com/tools/xcode/) and others. 
  * [pkg-config](http://pkg-config.freedesktop.org/wiki/) tool. 
  * [glib and gthread](http://www.gtk.org) libraries. 

Some other libraries can be [optionally included](https://github.com/FluidSynth/fluidsynth/wiki/Download#optional) at build time, providing additional functionality. 

## Common Tips

Get the FluidSynth sources [somewhere](Download). 

Execute CMake from the build directory, providing the source directory location and optionally, the build options. There are several ways. 

  * From a command line shell: 
        
        $ pwd
        fluidsynth-x.y.z
        $ mkdir build
        $ cd build
        $ cmake ..
        

The last command (cmake ..) can be modified by adding options. Common modifications include e g: 

  * -DLIB_SUFFIX= - make sure we don't put anything in /lib64, this is needed on 64 bit Debian/Ubuntu platforms 
  * -DCMAKE_INSTALL_PREFIX=/usr - this will overwrite instead of override an existing FluidSynth installation 
  * -Denable-ladspa=1 - ladspa is disabled by default, this will enable that functionality 
  * -DCMAKE_BUILD_TYPE=debug - if you want to help out and find bugs, this will make it easier to debug (but much worse performance) 

Valid values for boolean (enable-xxxx) options: 1, 0, yes, no, on, off. 

  * There are also several alternative CMake front-ends, if you don't want to use the command line interface: 
    * ncurses based program, for Linux and Unix: ccmake 
    * GUI, Qt4 based program, multiplatform: cmake-gui 
    * GUI, Windows native program: CMakeSetup.exe 

Here is a screenshot of cmake-gui configuring FluidSynth for Visual Studio 9 2008. You need to tell the program where is the source code and where you want the build directory. The program will prompt you which generator to run, you fill some options, and press two buttons: 

  * Configure: checks the libraries corresponding to your selections. You can press this button several times after changing options (minimum twice), until you get your best configuration results. 
  * Generate: once the configuration is successful and you are satisfied, it creates the project files. 

![configuring FluidSynth with CMake GUI in Windows](/apps/trac/fluidsynth/raw-attachment/wiki/BuildingWithCMake/cmake_fluid.png)

Finally, execute the build command. If you generated a project file, use your IDE to build it. If you used the Makefiles generator (the default in Linux and other Unix systems) then execute make, gmake or mingw32-make. 

There are many targets available. To see a complete list of them, type: 
    
    $ make help
    

The build process usually hides the compiler command lines, to show them: 
    
    $ make VERBOSE=1
    

There is a \"clean\" target, but not a \"distclean\" one. You should use a build directory different to the source tree. In this case, the \"distclean\" target would be equivalent to simply removing the build directory. 

To compile the developer documentation you need [Doxygen](http://www.doxygen.org) installed. Use this command from the root build directory: 
    
    $ make doxygen
    

## Building on Linux

If your distribution already has a packaged FluidSynth sometimes you can grab the build dependencies automatically by running a command such as 
    
    sudo apt-get build-dep fluidsynth --no-install-recommends
    

(This would work under Debian/Ubuntu) 

  * Note that after (un)installation (with \"sudo make install\" or \"sudo make uninstall\") you might need to run \"sudo ldconfig\" or you'll end up with a new executable calling the old library! 


## Building with MSYS2 on Windows
This is probably the easiest and most straightforward method.

### Requirements
* [MSYS2](http://www.msys2.org/)
* DirectX SDK for dsound. You probably already have this installed, so just ignore it. If you encounter issues with CMake later on, then you can [download it directly from Microsoft](http://msdn.microsoft.com/en-us/directx/default.aspx).

### Environment setup
1. Install MSYS2 in your preferred location and launch it.
2. Run `pacman -Syyu`. Let it update, close the window when requested
3. Launch MSYS2 again, either from the mingw32 (32 bit) or mingw64 (64 bit) shell. Choose based on your machine architecture.
4. Run `pacman -Syyu` and update again. This time it should pull more packages.
5. Once done, install all the dependencied needed by FluidSynth by running:
`pacman -S make mingw-w64-x86_64-pkg-config mingw-w64-x86_64-gcc mingw-w64-x86_64-cmake glib2-devel mingw-w64-x86_64-glib2 mingw-w64-x86_64-libsndfile`
**This is just an example for 64 bit systems. If you are running the 32 bit version, swap x86_64 for i686.**

### Building
Here's how to build the latest commit. If you want to build a specific version, download it, and skip to step 2.
1. Grab FluidSynths latest release tarball, as described [here](https://github.com/FluidSynth/fluidsynth/wiki/Download#source-archives).
2. Navigate into the source folder and create a new folder, we'll call it 'build'.
3. Navigate into that folder and run cmake on the previous directory, specifying the Makefile type
`cmake -G "MSYS Makefiles" ..`
4. You're set. Run `make` to build.

## Building with Cygwin on Windows
This method provides a full UNIX-like environment. _You might run into weird issues with compiled code, such as FluidSynth trying to load Linux audio drivers, or not being able to run FluidSynth without the specific Cygwin DLLs!_

### Environment setup
Install [Cygwin](https://www.cygwin.com/) following the setup, and selecting _at least_ the following packages (please note that they might already be marked for installation):

* gcc
* cmake
* glib

### Building
1. Grab FluidSynths latest release tarball, as described [here](https://github.com/FluidSynth/fluidsynth/wiki/Download#source-archives).
2. Navigate into the cloned repository and create a new folder, we'll call it 'build'.
3. Navigate into that folder and run cmake on the previous directory, specifying the Makefile type
`cmake -G "MSYS Makefiles" ..`
4. You're set. Run `make` to build.

## Building with MinGW on Windows
If you want to use MinGW and set environment variables manually, please download glib and dependencies from [gtk.org](http://ftp.gnome.org/pub/gnome/binaries/): 

64-bit Windows:
  * [glib-2.26](http://ftp.gnome.org/pub/gnome/binaries/win64/glib/2.26/glib_2.26.1-1_win64.zip)
  * [glib-dev-2.26](http://ftp.gnome.org/pub/gnome/binaries/win64/glib/2.26/glib-dev_2.26.1-1_win64.zip)
  * [pkg-config-0.23](http://ftp.gnome.org/pub/gnome/binaries/win64/dependencies/pkg-config_0.23-2_win64.zip)
  * [proxy-libintl](http://ftp.gnome.org/pub/gnome/binaries/win64/dependencies/proxy-libintl-dev_20100902_win64.zip)
  * [gettext-runtime-0.18](http://ftp.gnome.org/pub/gnome/binaries/win64/dependencies/gettext-runtime_0.18.1.1-2_win64.zip)

32-bit Windows:
  * [glib-2.28](http://ftp.gnome.org/pub/gnome/binaries/win32/glib/2.28/glib_2.28.8-1_win32.zip)
  * [glib-dev-2.28](http://ftp.gnome.org/pub/gnome/binaries/win32/glib/2.28/glib-dev_2.28.8-1_win32.zip)
  * [pkg-config-0.26](http://ftp.gnome.org/pub/gnome/binaries/win32/dependencies/pkg-config_0.26-1_win32.zip)
  * [proxy-libintl](http://ftp.gnome.org/pub/gnome/binaries/win32/dependencies/proxy-libintl_20100902_win32.zip)
  * [gettext-runtime-0.18](http://ftp.gnome.org/pub/gnome/binaries/win32/dependencies/gettext-runtime_0.18.1.1-2_win32.zip)

Unpack all required ZIPs (see above) to the same directory, a name without spaces, for instance **C:\\freesw**. Add **C:\\freesw\\bin** to the system PATH. To verify: Start button -&gt; Command Prompt 
    
    C:\\> pkg-config --list-all
    gio-2.0               GIO - glib I/O library
    gmodule-2.0           GModule - Dynamic module loader for GLib
    glib-2.0              GLib - C Utility Library
    gmodule-no-export-2.0 GModule - Dynamic module loader for GLib
    gthread-2.0           GThread - Thread support for GLib
    gobject-2.0           GObject - GLib Type, Object, Parameter and Signal Library
    
For instance, this is the layout of the directory with the dependencies installed: 
    
    C:\freesw\
    ├───bin
    ├───include
    │   └───glib-2.0
    │       ├───gio
    │       ├───glib
    │       └───gobject
    ├───lib
    │   └───glib-2.0
    │       └───include
    ├───manifest
    ├───pkgconfig
    ├───share
    │   ├───aclocal
    (...)
    

CMake 3.9.6 is available from [CMake](http://www.cmake.org/cmake/resources/software.html) official site. Let the installer to add CMake to the system path, and create a desktop shortcut icon. 

Obtain **dsound.h** and copy it to **C:\\freesw\\include**. Either install the Microsoft [DirectX SDK](http://msdn.microsoft.com/en-us/directx/default.aspx) or alternatively try [Google Code Search](http://www.google.com/codesearch?q=dsound.h&hl=en&btnG=Search+Code) to locate a copy of the header file. Some users have mentioned that the header contained in Wine might work.

Note: For simplicity you can unzip the dependencies above directly into your MinGW installation directory. 

Get [MinGW](http://mingw.org), for convenience you can use the [TDM Bundle installer](https://sourceforge.net/projects/tdm-gcc/files/TDM-GCC%20Installer/) (use at your own risk). 

Run CMake, opening the desktop icon shortcut. 

  * Select \"MinGW Makefiles\". 
  * Select the directory containing FluidSynth sources, and another directory for building (e.g. **./build**). 

Start mingw32-make on the command line to build the project: 
    
    >cd
    fluidsynth-x.y.z
    >cd build
    >mingw32-make.exe
    

## **Notes on compiling fluidsynth with mingw32 under Windows 10 by csw900**.

### Problem 1.

pkg-config was not found. I downloaded the .exe file and copied it to my mingw32\bin folder

### Problem 2.

How to install the downloaded dependencies.

A "belt and braces" approach is needed. Download, unzip and add the complete depencency
folders into the c:\mingw32\deps\bin folder. Also reconstruct the original directory structure
in the same folder putting all the executables into the bin folder. Add this folder to
the PATH so that the executables can be found and executed from the command line.

Make sure that cmake is on the PATH, check it can be executed from the command line.

### Problem 3.

libintl.dll cannot be found. (the linker calls it intl)

Copy libintl.dll into the ONLY directory the linker is looking.
It does not use the PATH and only looks in the one place. I changed its name so that
the name did not include the version.

I have no idea how it arrives at this path, but (for me) it is:
c:/mingw32/lib/gcc/mingw32/6.3.0

### Possible problem 4.

Windows 10 graphic interface does not allow forward slashes i.e. / in the PATH
and it does appear from other peoples comments that they may be necessary. I got them in
by using the command
set PATH=c:/mingw32/deps/bin;%PATH%


## Building with Visual Studio on Windows

You can get Visual Studio Express Community 2017, from [Microsoft](https://www.visualstudio.com/de/vs/visual-studio-express/). _Note: the Community 2017 edition supports many languages, but only C/C++ is needed. You don't need special options, just the defaults._

You can install glib using the [vcpkg](https://docs.microsoft.com/en-us/cpp/vcpkg) tool:
```
vcpkg install glib
```

Run CMake, opening the desktop icon shortcut. 

  * Select \"Visual Studio 2017\". 
  * Select the directory containing FluidSynth sources, and another directory for building.
  * Click \"Configure\"
  * Press \"Generate\"

Go to the build directory, and double click the file FluidSynth.sln, and build the solution. 

## Building on OS X

Get all requirements with [Homebrew](http://mxcl.github.com/homebrew/): 
    
    brew install fluidsynth pkg-config
    

Install XCode, \"DevSDK.pkg\" and \"CoreAudioSDK.pkg\" packages from your OS X install media. 

Run CMake from your Applications: 

  * Select \"Unix Makefiles\". 
  * Select the directory containing FluidSynth sources, and another directory for building (e.g. **./build**). 

Start make on the command line to build the project: 
    
    >cd
    fluidsynth-x.y.z
    >cd build
    >make.exe
    
