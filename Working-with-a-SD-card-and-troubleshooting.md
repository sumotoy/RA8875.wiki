After lot of tests ad hours spent on SD cards plus RA8875 (on Teensy 3.1) here's my results:

 - 1) You NEED to isolate the RA8875 with a 74hc125! This is a restriction of the RA8875 hardware and NO ALTERNATIVE (with ALL display I know).
 - 2) You NEED the last SD library by Paul Stoffregen! The original arduino/adafruit one will NOT work (see note about Bill Greyman's SDfat exception).
 - 3) You NEED a SERIOUS SD adaptor! Any chinese/ebay one will NOT work, even the simpliest one, ditto! Reason? many! Useless resistors, condensers, bad connections, etc.
If you have Eastrising display, do not think that onboard SD adaptor will work! It will NOT WORK, same reason, useless resistors, capacitors, long lines, etc.
The BEST SD adaptor that work 100% of the times I find is the one https://forum.pjrc.com/threads/16758-Teensy-3-MicroSD-guide?p=56149&viewfull=1#post56149, hand made! No useless stuff and short connections, the best.
 - 4) You NEED a branded ORIGINAL SD card! There are too many fakes around, and possible an HC one level 10.

Note:<br>
The SDfat from Bill Greyman will work but be sure to enable Spi Transactions flag on library (follow Bill's notes to do that #define ENABLE_SPI_TRANSACTION 1). The only problem I got
it's I was unable to use alternative NATIVE SPI lines with this library (only software SPI lines), maybe I'm wrong and someone can correct me but I cannot find a way to do that.
The SD card holder from Audio Board of PJRC worked, it's high quality and lines cannot be shorter! Since the audio card use most lines for audio you should be use the alternative SPI lines with that.

The results:<br>
Keeping lines shorter, using branded high-quality SD card, isolating the RA8875 with a 74hc125 worked! I can init the SD card at FULL SPEED.
The RA8875 should be isolated, it has pullup on SCLK, MISO, MOSI and will block the SD card for properly working, some users has success without isolating
the RA but it was really luky combinations of MCU, SDCard, library and whatever, do not expect that this will work forever, there are too many variables.

How Fast is?<br>
Do not expect that your image appear instantantly on screen because it will not happen! There are too many variables, the REAL speed of the SD card,
the wiring you are using, etc. Also keep in mind that SD library have to decode the bmp and actually only lines of pixels can be injected to the RA8875
(maybe in a near future I will find another solution).
 