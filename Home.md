# Welcome to the KEITHSDR wiki!

See details on specific Build Notes on the other pages as well as the individual README page for each.

The Libraries used for each build will vary over time. Most are common to all builds here though so are listed in a Library page.

### Spectrum Display Module Notes:

The spectrum portion of the code was written to be included into most any Arduino project using RA8875 display and having FFT data available such as we are doing using the OpenAudio_Library 32bit floating point version. It is taking advantage of a graphic controller Block Transfer Engine (BTE) which moves memory blocks around including to and from a hidden layer.  This is used to achieve a smooth waterfall scroll effect with almost no CPU overhead.  We only use a few commands to move a block of graphics memory, then write a single row of pixels in 1 function call each update cycle. The spectrum portion involves writing a single row of bars or dots each update cycle. 

On a Teensy 4.1 at 204KHz sample rate, a 1024FFT on both I and Q yields 1024 bins, mapped 1 bin per pixel, CPU is < 9% average and < 28% peak.

Looking at the RA8876Lite library is should be possible with small modification to use it.  Looks like the BTE_Move command we are using, which is collection of BTE src, dest and execute commands, is replaces but putBox and getBox.  The writeRect() is the same laying down an array of colors over a specified width. 

