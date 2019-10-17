# Send Effects: Example and Tutorial

The example below shows send effect routing that takes full advantage of modular mixing.

## A Delay Send that Loops Back to the Reverb Send

First, two Gig Bus Mixers, using different pan and level settings, route two Resonator voices to three stereo buses.
The Bus Route module, handling the send effects, routes the audio of the blue bus to two Delay modules and the audio of the orange bus to a reverb.

Notice that while the reverb's outputs connect back to Bus Route's orange returns, nothing is connected to Bus Route's blue returns.
In this case, the outputs of the Delay modules cross over and connect to inputs on Enter Bus.
The Enter Bus module merges the Delay effects onto both the orange bus and the red bus right before Bus Route handles the send effects.
This loop back trick allows a portion of the delay effect to make it through the master reverb, giving the whole mix a more natural sound.

Notice that the two Delay modules and the reverb are set to full wet.
And on Bus Route, the red bus sends are connected directly to the red bus returns, keeping the red bus as the only dry signal.
If unwanted phasing ever occurred from a send effect, the issue could be corrected with Bus Route's sample delays.

![Screen Shot](https://github.com/gluethegiant/gtg-rack/blob/master/images/BuildThisPatch-01.png)

## Build this Patch

Most of us learn best by doing.
Creating the above patch will teach both experts and beginners the use of Modular Bus Mixers.
And it sounds great.

1. Start with a sequencer and two voices.

* Add a Random Sampler and two Resonators from Audible Instruments

2. Add the mixer and effect modules as seen in the image above.

* From the Glue the Giant plugin, add two Gig Bus Mixers, one Enter Bus, one Bus Route, and one Bus Depot
* From the Fundamentals add two Delay modules
* From the Valley plugin, add the Plateau reverb
* You will also need an external module to connect to your audio outputs

3. Once you have the modules in the order you want, connect the sequencer to the voices and the voices to the mixer strips.

* Connect the T outputs of Random Sampler to the STRUM inputs of the Resonators as shown
* Connect the X outputs from Random Sampler to send the voltage (notes) to the V/OCT inputs of the Resonators
* To get sound from the voices, connect the ODD outputs of each resonator to the L/M/P inputs of each Gig Bus Mixer

4. Now connect up the Modular Bus Mixers to hear the sound of your patch.

* Connect the BUS OUT of each mixer module to the BUS IN of the next mixer module
* On Bus Route, connect each red bus send to the red bus returns (the red bus is currently dry)
* Now connect the left and right MIX OUT from Bus Depot to your external audio

(You should hear random resonating bell like sounds.
If not, compare your patch with the patch in the image until you find any missing connections.
You can click the On button on Bus Depot if you ever need silence while adjusting your patch.)

5. We'll now make the sequencer sound a little better.

* On Random Sampler, increase the LENGTH knob to something like eight
* Move the STEPS knob to the right
* You can freeze phrases by pressing the large t and X buttons on Random Sampler and also change the sequences with the DEJA VU knob
* You might also want to adjust the tempo with the RATE knob and play with the SPREAD

6. What if we give our Resonators different sounds?

* Adjust the BRIGHTNESS and DAMPING knobs on the bell sound of the first Resonator
* Now right click on the second Resonator and select Sympathetic strings
* Play with the STRUCTURE, BRIGHTNESS, DAMPING, and POSITION knobs until you get a string sound that you like

7. The patch is starting to sound decent, but it will be much better with mixing and effects.

* Add some reverb by routing Bus Route's orange SEND outputs to the Plateau inputs
* Then connect Plateau's outputs to the orange returns on Bus Route
* Turn down the dry signal in Plateau
* Now turn up the orange SEND knobs on the Gig Bus Mixers, giving the bell sound more reverb than you give the string sound

(Very nice!)

8. While we are playing with the Gig Bus Mixers, let's adjust some levels.

* Adjust the LEVEL knob of the first Resonator down a bit and pan it slightly to the left
* Pan the second Resonator slightly to the right

9. Now add delay.

* Connect the left blue send from Bus Route to the first Delay module
* Connect the right blue send from Bus Route to the second Delay module
* Now connect the OUT from the first Delay module to the right orange input on Enter Bus (creating a stereo cross over delay)
* CTRL click to add another out from the first Delay module to the right red input on Enter Bus (this will be our delay that doesn't go to the reverb)
* Connect the OUT from the second Delay module to the left orange and left red inputs on Enter Bus
* Now send some audio to the delay by adjusting the blue SEND knobs on the Gig Bus Mixers

10. Adjust the delay.

* Turn the MIX knobs all the way up on both Delay modules
* Turn the Feedback most of the way down on both Delay modules
* Now turn the TIME knobs up to your liking (they can go along with the rate you set on Random Sampler)
* By adjust the orange and red level knobs on Enter Bus, you can adjust how much of the delay goes to the reverb (orange bus)

Congratulations!
You have created a patch with modular bus routing.
Now customize the patch to make it your own.
Save it to play your VCV Rack music to a friend.
Or grow it with a few more modules and voices.
