# Using HMSL on Macintosh

## MIDI

HMSL currently sends to its own port, and listens for incoming MIDI on all available ports.

### Sending MIDI from HMSL to a synth

HMSL MIDI Source should show up as a possible MIDI source in your favorite MIDI-receiving program (such as Logic Pro's MIDI Environment). Many synths listen on all ports, but if yours does not you may have to explicitly select HMSL.

One way to test MIDI is to download and try [SimpleSynth](http://notahat.com/simplesynth/). HMSL Midi Source should show up under the MIDI Source dropdown. **Use the command `playnow c e f` to play a short sequence of notes.**

### Sending MIDI from a source to HMSL

HMSL already listens for MIDI on all available ports. If your MIDI source is not sending to HMSL, you may need to explicitly target HMSL in your source program itself. **Use the command `midi.monitor` to dump incoming MIDI hex data.** As your source sends MIDI data, you should see it dump to the screen.