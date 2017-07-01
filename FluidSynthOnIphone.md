Thanks go to John Swensen for providing these instructions. 

  1. Get the build_for_iphoneos.sh script from <http://pseudogreen.org/blog/>. This allows a person to easily compile an autoconf project for either the iPhone simulator or the actual iPhone target. It makes a static library for use with iPhone projects. 
  1. Get the [FluidSynth] 1.0.9 sources and untar them 
  1. Put the script in the same directory as the configure file. 
  1. Execute './build_for_iphoneos.sh simulator --disable-jack-support --disable-coreaudio --disable-coremidi --without-readline' for the simulator build or './build_for_iphoneos.sh device --disable-jack-support --disable-coreaudio --disable-coremidi --without-readline' for the device build 

Please see the [App Store Licensing FAQ](LicensingFAQ-AppStore) about possible licensing issues for iOS and App Store. 
