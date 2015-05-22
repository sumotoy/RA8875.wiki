After lot of tests ad hours spent on SD cards plus RA8875 (on Teensy 3.1) here's my results:

 - 1) You NEED to isolate the RA8875 with a 74hc125! This is a restriction of the RA8875 hardware and NO ALTERNATIVE (with ALL display I know).
 - 2) You NEED the last SD library by Paul Stoffregen! The original arduino/adafruit one will NOT work (see note about Bill Greyman's SDfat exception).
 - 3) You NEED a SERIOUS SD adaptor! Any chinese/ebay one will NOT work, even the simpliest one, ditto! Reason? many! Useless resistors, condensers, bad connections, etc.
If you have Eastrising display, do not think that onboard SD adaptor will work! It will NOT WORK, same reason, useless resistors, capacitors, long lines, etc.
The BEST SD adaptor that work 100% of the times I find is the one https://forum.pjrc.com/threads/16758-Teensy-3-MicroSD-guide?p=56149&viewfull=1#post56149, hand made! No useless stuff and short connections, the best.
 - 4) You NEED a branded ORIGINAL SD card! There are too many fakes around, and possible an HC one level 10.

![SPI fix](https://github.com/sumotoy/RA8875/blob/master/documentation/TeensyAdapter_schem3.png)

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

Still not working?<br>
I spent hours to fix this, tested with tons of SD cards. Not working? Well, you forget something or you think that your SD holder it's good because was working on Arduino UNO and SHOULD works on Teensy... Forget it!!<br> Teensy works at 3v3 and it's capable of high speed SPI so DO NOT USE CHINESE SD HOLDER, they are literally CRAP, even the simpliest one has useless resistors and shitty soldering, you need to place SD holder very near MCU to keep short as possible SPI lines! For isolating the RA8875 you -->MUST<-- use the 74hc125 and place NEAR MCU and SD card holder, the 74hc buffer will prevent SPI lines from RA8875 to interfere.

**New discovery on SD holder soldered in Eastrising boards:**
The Eastiring boards have a SD holder but I was unable to use it, too bad there's no schematics! After close analisys I discovered that this holder have a condenser for every SPI line, sigh! This cause high speed SPI signals to be corrupted! The SD standards ask for just 1 condenser as bypass on the 3v3 line, dunno why the chinese engineer that designed this board love so much condensers, he put condensers everywhere! I will go though this and I'm sure there's a way to bring to life this feature.
 