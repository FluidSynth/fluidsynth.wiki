Big changes: 

  * New CMake build system [plcl] 
    * Winbuild and Macbuild directories dropped 
    * Autotools build system is deprecated, but is still working 
  * Rewriting of thread safety [diwic] 
    * Two new settings control the thread safety mode. The default is to be backwards compatible. 

Smaller changes: 

  * Voice overflow settings [diwic] 
  * Possible to update polyphony, up to 65536 (and beyond initial setting) [diwic] 
  * Possible to update sample rate (jack driver updates sample rate correctly) [diwic] 
  * MIDI Bank Select handling fixed [plcl] 
  * Source files moved into different subdirectories [diwic] 
  * Can use RealTimeKit (on Linux) to get real-time priority [diwic] 
  * Shell commands for pitch bend and pitch bend range [monk] 
  * PulseAudio driver: specify media role, and allow pulseaudio to adjust latency [diwic] 
  * Bug fixes [diwic, plcl, KO Myung hun, Felix Krause, laurent, nshepperd] 

For a complete list of changes, please see the svn commit log. 
