# Supported Platforms

  * FluidSynth is developed on **Linux** and thus Linux usually has the most up to date support. 
  * It is also regularly tested on **Mac OSX** and there is a [README-OSX](/apps/trac/fluidsynth/browser/trunk/fluidsynth/README-OSX) accompanying the source code which describes installing on this platform. 
  * FluidSynth can also run on **Windows**, and building is supported with either MinGW or MSVC. 
  * We have had successful reports on FluidSynth running on **Solaris** and **OS/2**, but this is not officially supported. It's likely that it will also work on other platforms (most noteably Unix like operating systems). 

# Requirements

Starting with FluidSynth 1.1.0 the [glib](http://www.gtk.org) library is required (links to GTK+ page which also uses glib). 

Building [FluidSynth] requires your normal list of applications one would find on a system for building software (on Unix this includes gcc, autoconf, automake, etc). Most other externally used software is optional. 

### Optional

  * [libsndfile](http://www.mega-nerd.com/libsndfile/) - For rendering MIDI to audio files of different formats. 
  * [JACK](http://jackaudio.org) - Jack Audio Connection Kit, inter-application audio routing found on Linux and Mac OS X
  * [ALSA](http://www.alsa-project.org) - Modern audio system found on Linux. FluidSynth supports audio output and the ALSA MIDI sequencer
  * [OSS](http://www.opensound.com) - Open Sound System (the older Unix sound system) 
  * [PortAudio](http://www.portaudio.com) - Free, cross-platform, audio I/O library
  * [PulseAudio](http://www.pulseaudio.org) - Linux sound server
  * CoreAudio - Audio system found on Mac OS X
  * DirectSound - Sound drivers found on Windows sytems
  * [MidiShare](http://midishare.sourceforge.net) - Cross platform MIDI environment
  * [LASH](http://www.nongnu.org/lash) - LASH Audio Session Handler, session management support for ALSA and Jack applications
  * [LADSPA](http://www.ladspa.org) - Audio plugin architecture. FluidSynth can use LADSPA plugins (**enabling LADSPA support currently not recommended**)
  * Readline - For improved command line editing features in the built in shell

# Distributions

Many distributions have a package already for FluidSynth. 

  * Gentoo 
        
        emerge fluidsynth
        

  * Ubuntu or Debian 
        
        sudo apt-get install fluidsynth
        

  * Arch 
        
        pacman -S fluidsynth
        

  * Mac OS X   
With [Fink](http://www.finkproject.org/): 
        
        fink install fluidsynth
        

With [Homebrew](http://mxcl.github.com/homebrew/): 
        
        brew install fluidsynth
        

With [MacPorts](http://www.macports.org/): 
        
        sudo port install fluidsynth
        

**Please add to this section if you know how to install FluidSynth packages for a distribution not yet listed.**

# Source Archives

FluidSynth is also relatively easy to build from a source archive (on Unix like systems). Please see [BuildingWithCMake] for more detailed instructions of how to build FluidSynth from source. 

The [FluidSynth releases](https://sourceforge.net/projects/fluidsynth/files/) page contains released source archives of FluidSynth. 

Unpack the source using a command line shell: 
    
    $ tar -xvzf Downloads/fluidsynth-x.y.z.tar.gz
    

# Git

The FluidSynth git repository can be found at **git://git.code.sf.net/p/fluidsynth/code-git** and can be [browsed](https://sourceforge.net/p/fluidsynth/code-git/). 

Example check out of FluidSynth trunk using the command line Git client: 
    
    git clone git://git.code.sf.net/p/fluidsynth/code-git fluidsynth
    
