Some RA8875 devices come with a resistive touchscreen handled directly by the tft driver, this library support that already.<br>
But some vendors included a capacitive touchscreen based on FT5206 chip (I2C) and this library support it as well without use any external code!<br>
### Use your own Touch Library:

If you plan to use your own library for the resistive/capacitive/bionical/whatever touchscreen you can magically disconnect all the related code support from library by uncommenting *#define USE_EXTERNALTOUCH*<br>
### Use RA8875 internal FT5206 Capacitive Touch Library
Back to the capacitive touch screen, you need to connect to the I2C pin of your MCU, you need also a free pin for the Interrupt, Teensy can use almost any pin, UNO has hardcoded to pin 2.<br>Remember that Teensy 3 needs *2 pullup resistor on I2C lines*, I choosed 2.1Kb and I drive I2C at 400Khz from the library.<br><br>
### Please note that 0.70b5 has introduced some changes in that area so the following part of the wiki needs changes. Check the examples that coming with 0.70b5!<br>

In the RA8875UserSettings.h file inside _utility folder you have to uncomment *#define USE_FT5206_TOUCH*, this will trigger some stuff in the library and you finally have new commands available to play with.<br>As I said, I'm using interrupt but since I like to give user the most flexibility you can use your interrup routine as you wish and completely take control over it, so you can start with the easiest way where the library do most of the stuff for you to completely take control of the isr.<br>
There's an example ready for you in the library folder with a lot of comments...