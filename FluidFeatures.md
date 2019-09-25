This is a list of MIDI events that fluidsynth handles by default. That "handling" is either given by the General MIDI standard or the [[SoundFont]] spec.

**Note:** In order to control even more aspects of the sound synthesis (e.g. ADSR, low pass filter cutoff & resonance, reverb 
 & chorus amount) SoundFont modulators must be used.

## MIDI Message Implementation Chart

| MIDI Message   | Implementation Status |
| -------------- | ------------------ |
| NOTE_OFF       | :heavy_check_mark: |
| NOTE_ON        | :heavy_check_mark: |
| CONTROL_CHANGE | :white_check_mark: [See related table below.](#midi-control-change-implementation-chart) |
| MIDI_SET_TEMPO | :heavy_check_mark: |
| PROGRAM_CHANGE | :heavy_check_mark: |
| CHANNEL_PRESSURE | :heavy_check_mark: |
| KEY_PRESSURE | :heavy_check_mark: |
| PITCH_BEND | :heavy_check_mark:   |
| MIDI_SYSTEM_RESET | :heavy_check_mark: |

## MIDI Control Change Implementation Chart

| MIDI CC        | Implementation Status |
| -------------- | ------------------ |
| (000) BANK_SELECT       | :heavy_check_mark: Interpretation of MSB and LSB depends on [`synth.midi-bank-select`](http://www.fluidsynth.org/api/fluidsettings.xml#synth.midi-bank-select) |
| (001) Modulation Wheel        | :heavy_check_mark: SF2 default modulator |
| (005) Portamento Time | :heavy_check_mark: See PolyMono documentation in [/doc/polymono/FluidPolyMono-0004.pdf](https://github.com/FluidSynth/fluidsynth/raw/master/doc/polymono/FluidPolyMono-0004.pdf) |
| (006) DATA_ENTRY | :heavy_check_mark: MSB and LSB. |
| (007) Channel Volume | :heavy_check_mark: SF2 default modulator |
| (008) Balance | :white_check_mark: *non-standard* SF2 modulators. |
| (010) Pan | :heavy_check_mark: SF2 default modulator |
| (011) Expression | :heavy_check_mark: SF2 default modulator |
| (064) SUSTAIN_SWITCH | :heavy_check_mark: See documentation in [/doc/FluidSostenuto-005.pdf](https://github.com/FluidSynth/fluidsynth/raw/master/doc/FluidSostenuto-005.pdf) |
| (065) PORTAMENTO_SWITCH | :heavy_check_mark: See PolyMono documentation in [/doc/polymono/FluidPolyMono-0004.pdf](https://github.com/FluidSynth/fluidsynth/raw/master/doc/polymono/FluidPolyMono-0004.pdf) |
| (066) SOSTENUTO_SWITCH | :heavy_check_mark: See documentation in [/doc/FluidSostenuto-005.pdf](https://github.com/FluidSynth/fluidsynth/raw/master/doc/FluidSostenuto-005.pdf) |
| (068) LEGATO_SWITCH | :heavy_check_mark: see PolyMono documentation in [/doc/polymono/FluidPolyMono-0004.pdf](https://github.com/FluidSynth/fluidsynth/raw/master/doc/polymono/FluidPolyMono-0004.pdf) |
| (084) Portamento Control (PTC) | :heavy_check_mark: See PolyMono documentation in [/doc/polymono/FluidPolyMono-0004.pdf](https://github.com/FluidSynth/fluidsynth/raw/master/doc/polymono/FluidPolyMono-0004.pdf) |
| (091) Effects 1 Depth (Reverb Send Level) | :heavy_check_mark: SF2 default modulator |
| (093) Effects 3 Depth (Chorus Send Level) | :heavy_check_mark: SF2 default modulator |
| (098) NRPN_LSB | :heavy_check_mark: [See related table below](https://github.com/FluidSynth/fluidsynth/wiki/FluidFeatures/_edit#nrpn-control-change-implementation-chart) |
| (099) NRPN_MSB | :heavy_check_mark: [See related table below](https://github.com/FluidSynth/fluidsynth/wiki/FluidFeatures/_edit#nrpn-control-change-implementation-chart) |
| (100) RPN_LSB | :heavy_check_mark: [See related table below](https://github.com/FluidSynth/fluidsynth/wiki/FluidFeatures/_edit#rpn-control-change-implementation-chart) |
| (101) RPN_MSB | :heavy_check_mark: [See related table below](https://github.com/FluidSynth/fluidsynth/wiki/FluidFeatures/_edit#rpn-control-change-implementation-chart)
| (120) ALL_SOUND_OFF | :heavy_check_mark: |
| (121) ALL_CTRL_OFF | :heavy_check_mark: |
| (123) ALL_NOTES_OFF | :heavy_check_mark: |
| (124) Omni Mode Off | :heavy_check_mark: See PolyMono documentation in [/doc/polymono/FluidPolyMono-0004.pdf](https://github.com/FluidSynth/fluidsynth/raw/master/doc/polymono/FluidPolyMono-0004.pdf) |
| (125) Omni Mode On | :heavy_check_mark: See PolyMono documentation in [/doc/polymono/FluidPolyMono-0004.pdf](https://github.com/FluidSynth/fluidsynth/raw/master/doc/polymono/FluidPolyMono-0004.pdf) |
| (126) Mono Mode | :heavy_check_mark: See PolyMono documentation in [/doc/polymono/FluidPolyMono-0004.pdf](https://github.com/FluidSynth/fluidsynth/raw/master/doc/polymono/FluidPolyMono-0004.pdf) |
| (127) Poly Mode | :heavy_check_mark: See PolyMono documentation in [/doc/polymono/FluidPolyMono-0004.pdf](https://github.com/FluidSynth/fluidsynth/raw/master/doc/polymono/FluidPolyMono-0004.pdf) |

## RPN Control Change Implementation Chart

| RPN CC   | Implementation Status |
| -------------- | ------------------ |
| (000) RPN_PITCH_BEND_RANGE       | :heavy_check_mark: |
| (001) RPN_CHANNEL_FINE_TUNE        | :heavy_check_mark: |
| (002) RPN_CHANNEL_COARSE_TUNE | :heavy_check_mark: |

## NRPN Control Change Implementation Chart

All SF2 generators can be altered with NRPN Control Change messages. See section 8.1.2 in the spec. 
