While each build's list of required libraries will vary over time, most are constant.  

Here is a list of the required libraries and where to find them current as of the SDR_8875 build on Mar 8, 2021.  Some of these come with the TeensyDuino install so are already present in the hardware/teensy library folder

#include <SPI.h>              // included with Arduino

#include <Wire.h>             // included with Arduino

#include <WireIMXRT.h>        // gets installed with wire.h

#include <WireKinetis.h>      // included with Arduino

#include <ili9488_t3_font_Arial.h>      // https://github.com/PaulStoffregen/ILI9341_t3

#include <ili9488_t3_font_ArialBold.h>  // https://github.com/PaulStoffregen/ILI9341_t3

#include <RA8875.h>           // internal Teensy library with ft5206 cap touch enabled in user_setting.h
Note: a small mod is made to comment out the tft.print(val); and tft.print(" "); statements for the ringMeter() function.

#include <si5351mcu.h>        // Github https://github.com/pavelmc/Si5351mcu

#include <Encoder.h>          // Internal Teensy library and at C:\Program Files (x86)\Arduino\hardware\teensy\avr\libraries

#include <Metro.h>            // GitHub https://github.com/nusolar/Metro

#include <Audio.h>            // Included with Teensy and at GitHub https://github.com/PaulStoffregen/Audio

#include <OpenAudio_ArduinoLibrary.h> // F32 library located on GitHub. https://github.com/chipaudette/OpenAudio_ArduinoLibrary
