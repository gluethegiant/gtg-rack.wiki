# User's Guide to the Modular Bus Mixers

Mixing a VCV Rack patch to stereo output is a common task.
You can use monolithic rack modules that mimic real-world mixing consoles, but they don't take advantage of the power or flexibility inherent in a modular environment.
And other modular mixers tend to make it complicated to route multiple sounds to effect sends.

The Modular Bus Mixers from Glue the Giant are designed for flexible effect sends, mix groups, and audio bus routing similar to what can be found in modern DAWs.
They also provide features like auto faders, polyphonic stereo spread, and manual latency compensation.

![Screen Shot](https://github.com/gluethegiant/gtg-rack/blob/master/design/screenshot.png)

## Extra Contents

[How They Work](https://github.com/gluethegiant/gtg-rack/wiki/How-They-Work)

[Send Effects: Example and Tutorial](https://github.com/gluethegiant/gtg-rack/wiki/Send-Effects:-Example-and-Tutorial)

## Why Use Modular Mixers?

* The number of mixer modules grows and shrinks dynamically as your patches grow and shrink
* You can place mix groups or individual mixer strips next to audio sources
* Module placement can be both attractive and functional
* Specialty mixer strips for different sound sources
* Features like pop filters, auto faders, polyphonic stereo spread, input gain, and latency compensation
* Modular mixing inspires creative audio routing (just like modular synths inspire creative synthesis)
* Using modular mixers is fun

## An Overview of Each Module

### 1. Mini Bus Mixer

This mixer strip is perfect for sounds that sit steady in the middle of your mix, like a kick or a bass.

* One mono or polyphonic input
* Level knobs to three stereo buses
* 2x or 4x preamp-style gain on input (selected from the context menu)
* On button with CV input and pop filter

### 2. Gig Bus Mixer

The Gig Bus Mixer treats the red bus as a master bus and has post fader sends to the blue and orange buses.

* Stereo, mono, or polyphonic input
* Constant power pan
* Level knobs to three stereo buses
* Blue and orange levels are post red level (red is the master bus) 
* 2x or 4x preamp-style gain on inputs (selected from the context menu)
* On button with CV input and pop filter

### 3. School Bus Mixer

Use this mixer strip for any sound in your mix.
With CV inputs on almost everything, you can connect LFOs, master control knobs, envelop generators, and more.

* Stereo, mono, or polyphonic input
* Constant power pan with CV input and attenuator
* Pan CV input expects bi-directional source from -5.0 to 5.0 
* Three level controls, with CV inputs, to three stereo buses
* Post fader optional on two level controls (red becomes the master bus)
* 2x or 4x preamp-style gain on inputs (selected from the context menu)
* On button with CV input and pop filter

Note that panning rolls back seamlessly when the pan CV input, attenuator, and pan knob overload the pan circuit.

### 4. Metro City Bus Mixer

This mixer takes a polyphonic input and spreads the channels across the stereo field.
The pan knob controls the pan placement of the first channel from the polyphonic input (or the last channel if the REVERSE CHANNELS button is on).
The spread knob spreads the other polyphonic channels to the left or to the right.
The LED indicators give you a visual indication of the stereo spread.

Automate the pan with an LFO (bidirectional) on the CV input for a polyphonic pan follow that can be adjusted with the attenuator and spread knobs.
In this case, the attenuator determines the stereo width of the auto pan.
The spread knob creates a follow delay for each polyphonic channel, with up to one second of delay between each channel.
The light indicators give you an indication of how the channels follow each other in the stereo field.

Pan spread and pan follow are smoothed to allow for dynamic polyphonic channels.

* One polyphonic input
* Polyphonic stereo spread and pan follow with LED visuals
* Constant power pan with CV input and attenuator
* Pan CV input expects bi-directional source from -5.0 to 5.0 
* Reverse channel order on polyphonic spread or pan follow
* Three level knobs, with CV inputs, to three stereo buses
* Post fader option on two level controls (red becomes master bus)
* 2x or 4x preamp-style gain on polyphonic input (selected the from context menu)
* On button with CV input and pop filter

### 5. Bus Route

Connects standard effect sends and returns to your buses.

Bus Route also contains an optional integrated sample delay on each send.
These delays can be used for latency compensation.
For example, most effect modules in VCV Rack will create a latency of only one sample.
If you route to a single effect on the orange bus, you could add a one sample delay to your red bus to keep your audio in perfect sync.
This latency compensation of one sample is hardly noticeable, but some effects, including external plugins, can require latency compensation to prevent unwanted phase.
When latency is not documented by a plugin, a scope can be used to detect and correct for latency.

The integrated sample delays can also be used to create effects based on millisecond delays, or subtle time shifts on a bus or a mix group.
These delays are limited to 999 samples so they can be light on resources and set with sample accuracy.

* Three stereo sends
* Three stereo returns
* Three sample delay lines, one on each stereo bus send, with up to 999 samples of delay

Note: manually connect outputs to inputs on all buses that need pass through.

### 6. Enter Bus

For advanced routing, including loop backs from send effects, this utility module merges audio onto any bus.

* Three stereo inputs to three stereo buses
* Three bus input level knobs

### 7. Exit Bus

For advanced routing or a simple extension panel to expose the outputs of any bus module or bus mix.

* Three stereo outputs from three stereo buses

### 8. Road

Road will get your buses from mix groups to master effects and final output (and it has the best name of any VCV Rack module ever).

* 6 bus inputs (18 stereo buses) to one bus output (3 stereo buses)

### 8. Bus Depot

This module is placed at the end of your bus mixer chains.
When it is your only Bus Depot, or the last one, the stereo outputs are typically connected to the left and right channels of your audio device.

In addition to providing a master stereo output, Bus Depot adds vu meters and faders to mix groups.
In these cases, the bus output from Bus Depot is connected to Road or to another mix chain (although the stereo output can also be connected to the aux input of another Bus Depot when bus routing is not needed).

Bus Depot's on button controls an auto fader.
By changing the fader speed knob, the fades can go from providing a 20 millisecond pop filter to a long fade up or down of up to 17 seconds.

* Master level knob (applies level to all outputs) with CV input
* Aux input that accepts stereo, mono, or polyphonic cables
* Aux level control
* Left and right stereo output from the sum of three stereo buses and aux input
* Bus output (with aux input added to red bus)
* Left and right peak meters with a brief hold on peaks over 0dB
* Each meter light represents -6dB
* Output on/off button with a linear auto fader
* Auto fader speed knob, with CV input, sets fades from 20 milliseconds to 17 seconds

## Further Reading

More information can be found in the repo's [README](https://github.com/gluethegiant/gtg-rack) file.
