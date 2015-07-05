After lot of tests ad hours spent on SD cards plus RA8875 (on Teensy 3.1) here's my results:

 - 1) You NEED to isolate the RA8875 with a 74hc125! This is a restriction of the RA8875 hardware and NO ALTERNATIVE (with ALL display I know).
 - 2) You NEED the last SD library by Paul Stoffregen! The original arduino/adafruit one will NOT work (see note about Bill Greyman's SDfat exception).
 - 3) You NEED a SERIOUS SD adaptor! Any chinese/ebay one will NOT work, even the simpliest one! Reason? many! Useless resistors, condensers, bad connections, bad PCB design, bad soldering, bad quality.
If you have Eastrising display, do not think that onboard SD adaptor will work! It will NOT WORK, same reason, useless resistors, capacitors, long lines, etc, so forget it!.
The BEST SD adaptor that work 100% of the times I find is the one https://forum.pjrc.com/threads/16758-Teensy-3-MicroSD-guide?p=56149&viewfull=1#post56149, hand made! No useless stuff and short connections, keep near CPU with good decouplig capacitor for supply and short connection and you are in.
 - 4) You NEED a branded ORIGINAL SD card! There are too many fakes around, and possible an HC one level 10 taht it's not a fake.
 - 5) You have a (probably) shitty chinese SD card holder and you think that eliminate condensers, pullup resistors and series resistor will let you have the thing works? At 99% I will say... NO! I have tried do that but the quality of the chinese SD holder and the horrible PCB design that come with it will prevent you have something works.

***

### More analisys on SD cards<br>
Since I always had troubles with SD cards and Teensy, one day I connected the oscilloscope and tested several cards to see waveforms and levels. The conclusion is that some SD cards have very weak signals, this results in a very sensitive device. Also I have noticed that some SD cards has a MISO output with leves that are near the acceptable zone (or under) so the CPU can easily missing data. I was think to create an SD holder with a a high speed driver/level converter in the future, I'm sure that this will solve the problem.<br>
You may ask why it works well with low speed CPU... Well, I suppose that at low speed the CPU it's able to handle this or simply the SD cards produce weak signals at high SPI speed!<br>

***

### What worked<br>
Till now, the best SD card holder it's the one mounted on the PJRC Audio Board because it's good quality and wires are really short.<br>
A cheap (and homemade) solution is this: https://forum.pjrc.com/threads/16758-Teensy-3-MicroSD-guide?p=56149&viewfull=1#post56149<br>


***

### SD fakes<br>
Fakes? Yes! I'm sorry but this is a chinese phenomenon, they are creating so many fakes that actually I buy stuff only from credited distributors or factories. From time to time I use to buy some cheap stuff on shops around here (I'm in chinatown) and most of the time are fakes, nice packaging, nice decals but the stuff it's a miserable shit. So please buy at list one card from a credited distributor, you will have one surely working card to use as reference. A good one it's the San Card ULTRA HC10.<br>
A pray for chinese counterfakers, doing that you will ruin your business! You maybe sell a lot now but in the future nobody will ever buy or trust your business.


***

### The SPI problem with RA8875<br>
RA8875 uses SPI mode 3, SD uses SPI mode 0, they are not compatible in the same SPI BUS! Solution? You may isolate RA8875 SPI bus completely with the following schematics (tested, work!)<br>
![SPI fix](https://github.com/sumotoy/RA8875/blob/gh-pages/images/TeensyAdapter_schem3.png)<br>
I also suggest to put a 10K pullup resistor on the SD CS line (between that line and 3v3, not showed in the schematics above), this will force the SD card to stay disabled and not interfere with other SPI devices!<br>

### Note aboud SD libraries:<br>
The SDfat from Bill Greyman will work but be sure to enable Spi Transactions flag on library (follow Bill's notes to do that #define ENABLE_SPI_TRANSACTION 1). The only problem I got
it's I was unable to use alternative NATIVE SPI lines with this library (only software SPI lines), maybe I'm wrong and someone can correct me but I cannot find a way to do that.
The SD card holder from Audio Board of PJRC worked, it's high quality and lines cannot be shorter! Since the audio card use most lines for audio you should be use the alternative SPI lines with that.

### The results:<br>
Keeping lines shorter, using branded high-quality SD card, isolating the RA8875 with a 74hc125 worked! I can init the SD card at FULL SPEED.
The RA8875 should be isolated, it has pullup on SCLK, MISO, MOSI and will block the SD card for properly working, some users has success without isolating
the RA but it was really luky combinations of MCU, SDCard, library and whatever, do not expect that this will work forever, there are too many variables.

### How Fast is?<br>
Do not expect that your image appear instantantly on screen because it will not happen! There are too many variables, the REAL speed of the SD card,
the wiring you are using, etc. Also keep in mind that SD library have to decode the bmp and actually only lines of pixels can be injected to the RA8875
(maybe in a near future I will find another solution).

### Still not working?<br>
I spent hours to fix this, tested with tons of SD cards. Not working? Well, you forget something or you think that your SD holder it's good because was working on Arduino Uno and **should **works on Teensy... Forget it!!<br> Teensy works at 3v3 and it's capable of high speed SPI (30Mhz) so **do not choose chinese SD holders**, they are literally CRAP, even the simpliest one has useless resistors, shitty PCB design and soldering, you need to place SD holder very near MCU to keep short as possible SPI lines! For isolating the RA8875 you -->MUST<-- use the 74HC125 and place NEAR MCU and SD card holder, the 74hc buffer will prevent SPI lines from RA8875 to interfere, also try put a pullup 10K resistor between 3v3 and SD CS line.

**New discovery on SD holder soldered in Eastrising boards:**
The Eastrising boards have a SD holder but I was unable to use it, too bad there's no schematics! After close analisys I've discovered that this holder have a condenser for every SPI line, sigh! This cause high speed SPI signals to be corrupted!<br>The SD standards ask for just 1 condenser as bypass on the 3v3 line, dunno why the chinese engineer that designed this board love so much condensers, he put everywhere! I will go though this and I'm sure there's a way to bring to life this feature.
 