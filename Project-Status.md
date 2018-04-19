## Apr 18, 2018
I've been busy the last few weeks but have certainly been thinking about the project in my downtime and hacking away at things here and there. The first real audio processing module I want to complete is something for live coding. That seems like the fastest way to make this thing actually usable and it provides a way to prototype other modules.

I spent some time thinking about what the ideal user interface would look like, as well as about what would be the best starting point. Eventually, I'd like to have text boxes on the modules themselves but as we don't have any sort of text input GUI component yet I settled for using an external text editor. This also aligns with my habit of using vim for everything ;)

As for the livecoding language, I've determined that the easiest and most flexible approach is probably to run a process which communicates audio via stdin/stdout. Then users can choose any language and just recompile when they want to hear changes. The module will watch the file for changes and reload if necessary.

In getting this module started I've had to add some new functionality to the module GUIs. In particular, there is a new trait `ModuleGui` which can be implemented for a module type in order to specialize the interior of its GUI. For now, the module has control over everything under the jacks, but eventually I'd like to give it total control over it's own GUI. I'm not yet sure how to best implement that abstraction at this point.

It's becoming apparent that I need to do something to make GUI layout less fragile. Counting pixel offsets isn't going to cut it much longer...

## March 12, 2018
Added an AudioIO module that runs a JACK client underneath. There's not much you can do with it yet other than connect it to itself.

## March 8, 2018
Modules can be created and connected using the mouse. Two simple example modules exist. The first, Counter, produces an increasing sequence of numbers. The other, Printer, prints any input into it out to the console. Module communication is implemented via futures-rs and has very low overhead - my machine can do over 1 million context switches per second!

Here is a slightly outdated screenshot demonstrating the current state of the GUI:
[[2018-02-15-193935_3600x1080_scrot.png]]