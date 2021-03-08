
This SDR radio is very simple to build as far as construction projects go.  Ignoring packaging here is the list of major components to get a working receiver going on the SDR_8875 build.  Other builds exist with different display screens and controllers.  The transmit portion is under development. This is a new project so components will change with continuous improvements made.

Displays: 800x489 RA8875 based with capacitive touchscreen.  4.3" to as high as 10" are available, used a 4.3" so far.  From buydisplay.com manufactured by EastRising.com.

Teensy 4.0 or 4.1 for more IO pins.

Teensy Audio backpack module for Teensy 4.X

Teensy 4.X ethernet jack (future use)

12V and 5V power supply

si56351A (or other versions) PLL clock module

QRP Labs RX module at https://qrp-labs.com/receiver.html

High PPR encoder for VFO.  using a 600ppr, 300ppr probably fine also. (ppr = pulses per revolution).  You will need a knob for this.  A 2 inch diameter spinner knob is similar to most commercial radios and can be found in several places.

Various potentiometers and encoders can be added for things like volume and feature operation.  These are not implemented yet as of 3/8/2021, using the touch screen only so far other then the VFO knob.

10 band Preselector board for SV1AFN (optional) for improved out of band strong signal rejection performance.  This board also switches an attenuator and preamp

Fixed or programmable attenuator (optional). Using a PE4302 module with 31dB total attenuation in 0.5dB steps.

Preamplifier (optional). One example is a HF-150Mhz preamp called "LaNA HF".  There are many inexpensive wideband amp modules you can try.

Audio amplifier.  Can use a line level connection to your PC audio input jack or direct to amplifier speakers.  Or add an inexpensive 1 to 7W mono or stereo amplifier module and a speaker(s).  No stereo effects in use yet, but likely some day.

