# API Specification for Saving and Loading Presets - v0.2
The NDLR can communicate via ‘serial over USB’ via serial commands to read/write
the Presets, Patterns, Rhythms, & Chord Sequences. There is some boundary condition checking however
it is not bullet proof.

This is not a Preset librarian app but can be used to create such an application. If
you are handy cutting and pasting, you could use these commands to clumsily save and
load your data in a terminal app.

## Serial Terminal
[Cool Term](https://download.cnet.com/CoolTerm/3000-2094_4-10915882.html) is a serial terminal program that was tested and available at CNET. We do not endorse CoolTerm or take responsibility if you download a virus etc. Always download with caution! :-)
For debug testing…
In menu: Connection -> Options turn on “line mode” via radio button
In menu: Connection -> Options turn on “local echo”
