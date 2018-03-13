## March 12, 2018
Added an AudioIO module that runs a JACK client underneath. There's not much you can do with it yet other than connect it to itself.

## March 8, 2018
Modules can be created and connected using the mouse. Two simple example modules exist. The first, Counter, produces an increasing sequence of numbers. The other, Printer, prints any input into it out to the console. Module communication is implemented via futures-rs and has very low overhead - my machine can do over 1 million context switches per second!

Here is a slightly outdated screenshot demonstrating the current state of the GUI:
[[2018-02-15-193935_3600x1080_scrot.png]]