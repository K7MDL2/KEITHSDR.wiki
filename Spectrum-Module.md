The spectrum portion of the code was written to be included into most any Arduino project using RA8875 display and having FFT data available such as we are doing using the OpenAudio_Library 32bit floating point version. It is taking advantage of a graphic controller Block Transfer Engine (BTE) which moves memory blocks around including to and from a hidden layer.  This is used to achieve a smooth waterfall scroll effect with almost no CPU overhead.  We only use a few commands to move a block of graphics memory, then write a single row of pixels in 1 function call each update cycle. The spectrum portion involves writing a single row of bars or dots each update cycle. 

On a Teensy 4.1 at 204KHz sample rate, a 1024FFT on both I and Q yields 1024 bins, mapped 1 bin per pixel, CPU is < 9% average and < 28% peak.

At 102.4Khz sample rate with a 2048IQ FFT, giving us 2048 bins, presenting the center 800 on screen with 1:1 bin/pixel mapping we are seeing 24% max and 4% average CPU.  This is a 3/10/2021 screen shot at this rate with FT-8 in center and CW signals to the left 12-18KHz down band.

![UI Screenshot 3-10-2021](https://github.com/K7MDL2/KEITHSDR/blob/main/SDR_RA8875/Pictures/3-10-2021%20ScreenShot.jpg)

Looking at the RA8876Lite library is should be possible with small modification to use it.  Looks like the BTE_Move command we are using, which is collection of BTE src, dest and execute commands, is replaces but putBox and getBox.  The writeRect() is the same laying down an array of colors over a specified width. 

