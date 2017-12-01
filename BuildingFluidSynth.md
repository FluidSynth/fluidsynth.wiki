# Note: Auto-tools build system is deprecated!

This page describes building FluidSynth using the deprecated Auto-tools build system and will be removed next major release. You perhaps want to consider building [[FluidSynth using CMake|BuildingWithCMake]], **as it is very likely that you will run into some issues, especially on Windows**.

***

# Tips on building FluidSynth

Here you will find some information on building FluidSynth on various platforms from the subversion repository. 

Note: the auto-tools based build system described in this page is deprecated. The new build system is based on CMake, please turn to the [new documentation page](BuildingWithCMake). 

Linux packagers please also read the [notes for packagers page](NotesForPackagers). 

# Ubuntu Linux

These instructions are specifically for Ubuntu 7.10 (Gutsy) but also contains information applicable to other Linux distributions. In particular the package install commands are Ubuntu centric. 

## Install packages

If your system is not yet setup for building source code you'll want to run the following commands from a shell: 
    
    
    sudo apt-get install build-essential automake libtool 
    
    sudo apt-get install subversion
    
    

Optional functionality can be obtained by installing additional development packages: 
    
    
    sudo apt-get install libasound2-dev               # For ALSA drivers (audio output and sequencer)
    
    sudo apt-get install lib64asound2-dev             # Same as above but for 64 bit systems
    
    sudo apt-get install libjack-dev                  # For Jack audio driver
    
    sudo apt-get install lashd lash-bin liblash-dev   # For LASH audio application session management support
    
    sudo apt-get install libreadline5-dev             # Readline command editing at the FluidSynth shell
    
    sudo apt-get install lib64readline5-dev           # Same as above but for 64 bit systems
    
    

Tip: if you want all the development packages needed to build the latest released version of [FluidSynth], try: 
    
    
    sudo apt-get build-dep fluidsynth
    
    

## Checking out from subversion

Run the following command to checkout FluidSynth into a sub directory called **fluidsynth**: 
    
    
    svn co https://fluidsynth.svn.sourceforge.net/svnroot/fluidsynth/trunk/fluidsynth
    
    

## Building the code

Running the following commands will build and install FluidSynth. 
    
    
    cd fluidsynth
    
    ./autogen.sh
    
    ./configure
    
    make
    
    sudo make install
    
    

# Windows

Checkout the source from subversion (as described in the **Ubuntu Linux** section) or get a source tarball and extract it somewhere. 

FluidSynth can be built in Windows either by using Visual Studio, Cygwin or MinGW+MSYS. There are likely other methods as well. It can be cross compiled from Linux too!.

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

## Cygwin

**FIXME** This needs to be better documented and tested. 

**Note:** It seems that the configure stage of FluidSynth doesn't result in a successful build. This will be remedied in future versions when we switch to using glib as a portability library. 

Install [Cygwin](http://www.cygwin.com/) with the following packages (possibly others as well?): 
    
    
    autoconf
    
    automake
    
    gcc-mingw-g++
    
    libtool
    
    pkg-config
    
    readline
    
    subversion
    
    

Checkout the source from subversion or get a source tarball and put it within the Cygwin environment. Run the same steps as described in the **Building the code** section of **Ubuntu Linux**. 

## Visual Studio

A Visual Studio project file is distributed in the FluidSynth source code. 

  * Install the glib Dev package from <http://www.gtk.org/download-windows.html>. 
  * Install the Microsoft DirectX SDK or alternatively some users have mentioned that the dsound.h header might work from [Wine](http://www.winehq.com). 
  * Checkout [FluidSynth] from subversion or get a source tarball. 
  * Open the project file at the location: **fluidsynth\\winbuild\\fluidsynth.sln**
  * Add paths for Glib and dsound dependencies to the project build (includes and libraries) 

Some temporary solutions, until properly addressed: 

  * Edit src/fluid_aufile.c and change **#include \"config.h\"** to **#include \"config_win32.
h\"**
  * For the release build: In Project Properties -&gt; Linker -&gt; Input -&gt; Additional Dependencies copy the entry from Debug to Release builds. Do this for both Fluidsynth and Fluidsynth_dll projects. 

Build it, at which point you should get a fluidsynth.exe command shell executable and shared FluidSynth library. 

## MinGW + MSYS

  * Install [MinGW](http://www.mingw.org/) with g++ support (re-run installed C:\\MinGW\\MinGW-x.x.x.exe if g++ not installed initially) 
  * Install [MSYS](http://www.mingw.org/) shell environment 
  * Extract the following packages to C:\\MinGW\\ from [GTK+ Download For Windows](http://www.gtk.org/download-windows.html): 
  * pkg-config (Tool binaries) 
  * glib (Binaries and Dev) 
  * gettext (Binaries and Dev) 
  * proxy-libintl 
  * Obtain dsound.h and copy to C:\\MinGW\\include from: 
  * [DirectX SDK](http://msdn.microsoft.com/en-us/directx/default.aspx)
  * Or try [Google Code Search](http://www.google.com/codesearch?q=dsound.h&hl=en&btnG=Search+Code) to locate a copy of dsound.h from the DirectX SDK 
  * Optionally build and install [libsndfile](http://www.mega-nerd.com/libsndfile/) (from within MSYS shell): 
  * Download and extract sources to ~/ for example (C:\\MSYS\\1.0\\home\\USER) 
  * cd ~/libsndfile-x.x.x 
  * ./configure &amp;&amp; make 
  * If build fails in examples/ do the following: 
  * cd src &amp;&amp; make install 
  * mkdir /usr/local/lib/pkgconfig 
  * cp sndfile.pc /usr/local/lib/pkgconfig 
  * If build didn't fail in examples, just do: 
  * make install 
  * Download and extract [FluidSynth] tarball to ~/ and build (from within MSYS shell): 
  * export PKG_CONFIG_PATH=/mingw/lib/pkgconfig:/usr/local/lib/pkgconfig 
  * cd ~/fluidsynth-x.x.x 
  * ./configure 
  * make 
  * make install 

# Mac OS X

**Note:** Extracted from the [README-OSX](/apps/trac/fluidsynth/browser/trunk/fluidsynth/README-OSX) supplied by Ebrahim Mayat and distributed with the source code. 

**Requirements**

  * \"XcodeTools.mpkg\",\"DevSDK.pkg\", \"CoreAudioSDK.pkg\" packages (The Tiger Install DVD). 
  * Fink installation &lt;<http://fink.sourceforge.net>&gt;
  * libgnugetopt-1.2, readline-4.3, ladspa-1.12 and ladspa-cmt-1.15 from fink: e.g. \"fink install libgnugetopt\" 
  * midishare-1.92-macosx &lt;<http://midishare.sourceforge.net>&gt;
  * Jack OSX version 0.74 &lt;<http://www.jackosx.com>&gt;
  1. Edit the \"/usr/local/lib/pkgconfig/jack.pc\" file using your favorite Unix editor and in the \"Libs\" line, replace \"ljack\" with \"-framework Jack\" 
  2. cd to the fluidsynth directory and in the configure script, substitute \"-lmidishare\" with \"-framework MidiShare\". 
  3. Run configure with the following options (all on one line in a text editor, then copy and paste into Terminal): 
    
    
    PKG_CONFIG_PATH=/usr/local/lib/pkgconfig ./configure --enable-midishare --disable-lash
    
    

This should result in 
    
    
    **************************************************************
    
    Summary:
    
    ALSA:                  no
    
    OSS:                   no
    
    MidiShare:             yes
    
    JACK:                  yes
    
    CoreAudio:             yes
    
    LADSPA support:        no
    
    LASH support:          no
    
    LADCCA support:        no
    
    Readline:              no
    
    Debug:                 yes
    
    Profiling:             no
    
    **************************************************************
    
    

  4. As root run: 
    
    
    make && make install
    
    

# Solaris / OpenSolaris?

This platform is not officially supported, but it seems like just a small patch is needed for [FluidSynth] 1.0.9 to build correctly on this platform. See [#52](/apps/trac/fluidsynth/ticket/52) for a link to this patch. After the patch is applied, you should rund autogen.sh. 
