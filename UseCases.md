FluidSynth use cases: 

    Use case
    Separate audio thread
    Needs audio real-time response
    More than one MIDI thread 

    Fast-render
    no
    no
    no 

    dssi
    no?
    yes?
    no? 

    Swami
    yes
    yes?
    yes? 

    Play along with midi track
    yes
    yes
    yes 

    Jack MIDI driver
    yes, and midi in audio thread!
    yes
    sometimes 

### Separate audio thread

Means that while some thread calls MIDI functions such as fluid_synth_noteon, another thread can simultaneously call fluid_synth_one_block 

### Needs audio real-time response

Fluid_synth_one_block needs to complete in a fixed time, i e low-latency. (If this property is not set, we don't need a return queue thread.) 

### More than one MIDI thread

Two or more threads can call MIDI functions (such as fluid_synth_noteon) simultaneously. 

In Fluidsynth executable, we have up to three MIDI threads: 

  * Midi file player 
  * Midi driver 
  * Shell 
