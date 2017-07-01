This is a pure bug fix release compared to 1.1.4. 

The following bugs are fixed: 

  * Autotools build resulted in the wrong version number for libfluidsynth.so (reported by plcl, Takashi Iwai) 
  * One symbol was dropped from libfluidsynth.so - this symbol was not part of the public API though. (reported by Alessio Treglia) 
  * Windows 64 bit: Wrong prototype declaration for MIDI (reported by Graham Goode) 
  * JACK: Using jack_free instead of free when needed. Note that this might require a later version of JACK than previously. (reported by Graham Goode) 
  * Update Free Software Foundation address (reported by ogetbilo) 
