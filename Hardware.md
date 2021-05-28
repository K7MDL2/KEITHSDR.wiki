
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

As of March 30 is is a condensed list with some price estimates.  This is derived from looking at my desktop build which is a full working RX with a VFO pot and several I2C encoders for MF and other uses.

The 4.3" display (7" on the way) (capacitive touch is only a few dollars more). (Maybe $45 shipped)
SV1AFN BPF board (about $96 shipped I think)
LaNA HF preamp (maybe $15)

PE4302 Digital Step Attenuator (maybe $18)

RG316 SMA interconnect cables (these can add up - assume $4 to $5 each - about 7 needed)

MCP 23017 I2C port Expander to drive the BPF board and save some GPIO pins. ($10 maybe).

DuPPa I2C encoder boards (Optional but really nice for daisy chaining up to 128 knobs on I2C - maybe $9 each shipped).

RGD LED encoders (Optional but add glitz! - maybe $2 each)

Knobs medium and small with translucent caps or rings for the RGB LED

Misc hookup wire

16 conductor ribbon cable and connectors

Multiple 2, 3, 4, 5 pin JST-XH and Molex locking PCB connectors and crimp pins

QRP-Labs RX board )modified for 192KHz - so 2.2nf caps and no transformers installed. (maybe $20 shipped?)

Si5351A modules = Etherkits crystal or optional TCXO, or standard online $5 crystal 25ppm module. ($12 etherkits TCXO shipped)

Optional - Si5351C module and 10Mhz OCXO - (About $50 if you can find one - W7GLF and I are making about 10 more, likely with auto switch to10Mhz and small enough to fit in a FT817.  We have 1 C version chips)

Heat sinks and voltage regulators for 3.3 and 5VDC with filter caps (I use SMD 22uF or 47uF 25V tantalum and axial or SMD 0.01uF caps)

Perfboard, large for a motherboard ($10)

Stacking sockets to stack the Teensy Audio Card 

Teensy 4.1 and multiple sockets (~$35)

Teensy Audio card for 4.1 $12

Optional inline audio ground loop isolator for connection a PC. (~$7)

Coaxial PCB mount power jack and cord

Teensy optional Ethernet jack kit (~$9)

Case to put everything in ($0 to $80)

3W stereo speaker amp module with onboard volume control - I put 3 JST-XH connectors on it, perfect fit. ($7)

Speakers, 3W, 1 pair ($10)

Ferrite beads: Large, medium and small for good measure, such as on any audio cable.  I also twist my cables. (0 up to $15)

SMA right angle connectors to help things fit in my small case ($5 each)

SMA edge mounted connectors for RX board and optional OCXO board. ($1 to $4 each)

John's 40pin to 14 pin header adapter for the RA8875 type displays ($priceless!)



