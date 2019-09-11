# Guide to Glue the Giant's Rack Modules

You have found one of the easiest and most flexible ways to mix your VCV Rack patches to a stereo output. Glue the Giant's modular bus mixers chain three stereo buses that can be used for a master bus and effects buses or any routing you can imagine.

When using modular bus mixers, you decide where on the rack to include each of your mixer strips, how many to include, and where and when to route your audio buses. There are already modules that can mix VCV Rack patches to stereo outputs, but this is a common task and having another option is a good thing.

### Example Usage
A simple setup might include a bass sound to the Mini Bus module and a melody to the School Bus module (a module that could include a bi-directional LFO connected to the pan CV to create a constant power auto pan). The Bus Route module can send both sounds to a single reverb effect on the orange bus and keep the red bus connected as the master bus.

The red knobs on the mixer modules would then control master levels. The orange knobs would control how much of each instrument is sent to the reverb, allowing the amount of reverb on the bass to be tamed.

All bus mixer modules on your rack connect through the bus inputs and outputs until the Bus Depot module. The Bus Depot turns them into a stereo mix.

If the above text was confusing, try [A Letter to a Troubled VCV Forum Member](https://github.com/gluethegiant/gtg-rack/wiki/A-Letter-to-a-Troubled-VCV-Forum-Member).

For technical information about each module, view the repo's [README](https://github.com/gluethegiant/gtg-rack) file.

### Design Philosophy
Keep it modular. Keep it simple. With mixers, that means fewer places to control levels and not more. Use knobs. Knobs are cooler than sliders. Finally, do something a little different.

![Screen Shot](https://github.com/gluethegiant/gtg-rack/blob/master/design/screenshot.png)

### Feedback
If you produce or see a video that shows the Glue the Giant modular mixers in use, please share it here. If you have any feedback, suggestions, or find any bugs, just open an issue.