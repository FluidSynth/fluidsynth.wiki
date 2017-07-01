**Q: Can I consider the below to be legal advice?**

A: NO. It is written by a layman and is not guaranteed in any way to be free from errors. 

**Q: Can I include FluidSynth in my closed-source commercial project?**

A: That depends. FluidSynth is licensed under LGPL, which (unlike GPL) makes it possible to dynamically link with code under other licenses. Two important things to remember: 

  * The end user of your project must be able to change/upgrade the FluidSynth part of the project independently of you. This is usually solved by shipping FluidSynth as a separate library (so/dll) file instead of linking the source code directly. 
  * All changes to FluidSynth itself (i e the so/dll) must be made available under the terms of the LGPL. 

More information about LGPL is available on <http://www.gnu.org>. 

**Q: Can I include FluidSynth in an iPhone app which I sell on Apple's app store?**

A: Please see [this page](LicensingFAQ-AppStore) for information. 

**Q: I'm willing to pay for a commercial license of FluidSynth. Is there someone I can contact?**

A: The FluidSynth project has so many contributors (and thus copyright holders) that contacting them all, asking for their consent etc, would be very difficult. 

**Q: What about VST and ASIO?**

A: The VST and ASIO headers are incompatible with LGPL as they forbid redistribution. However it should be possible anyway via dynamic linking (just keep FluidSynth in one library and the headers in another). For VST, nobody has done that yet. Contributions are welcome. For ASIO, you can compile [FluidSynth] with [[PortAudio](http://www.portaudio.com)] support, and compile PortAudio with ASIO support. 

**Q: Can I use FluidSynth to make commercial music?**

A: Yes, definitely! FluidSynth can not claim anything when it comes to the sound output. Just check the license conditions on the **input** to FluidSynth - i e the midi input and the soundfonts. 
