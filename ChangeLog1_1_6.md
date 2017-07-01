## Fixes and changes

  * Handle MIDI End of track events, ticket [#101](/apps/trac/fluidsynth/ticket/101) (Matt Giuca) 
  * Prevent broken rendering after an voice overflow, ticket [#100](/apps/trac/fluidsynth/ticket/100) (diwic) 
  * Enable long arguments where available (plcl) 
  * Windows: Install fluidsynth.pc (pkg-config spec), ticket [#102](/apps/trac/fluidsynth/ticket/102) (plcl) 
  * Mac OS X Lion: Fix build failure, ticket [#105](/apps/trac/fluidsynth/ticket/105) (twobits) 
  * Linux: Prevent libdbus crash (diwic) 

## Test results from the FluidSynth tester program

**Tester**
**Test Case**
**Result**

    S Christian Collins 
    SoundFont compatibility: Proper rendering of modulators, etc 
    OK 

    S Christian Collins 
    Voice stealing logic 
    OK 

    S Christian Collins 
    Reverb and chorus 
    OK 

    Sven Meier 
    Windows build (using mingw-w64) 
    OK 

    Sven Meier 
    OS X build 
    Untested 

    Bernd Casper 
    jOrgan setup 
    Untested 

    Aere Greenway 
    QSynth setup 
    OK 

    Aere Greenway 
    Low memory and slow CPU environment 
    OK 

    Matt Giuca 
    Linux build (using Ubuntu) 
    OK 

    Matt Giuca 
    Fast rendering 
    OK 

    Matt Giuca 
    FluidSynth as backend to DOSBox 
    OK 
