"Adafruit RA8875 Driver Board for 40-pin TFT Touch Displays":http://www.adafruit.com/products/1590
!https://github.com/sumotoy/RA8875/blob/gh-pages/images/adafruit.JPG(adafruit)!
This board doesn't have any TFT, you should provide yourself. It's a simple board with RA8875 and a level converter (74HC4050) plus other some accessory component, it has the resistive touch-screen connectors and works only in SPI, doesn't have Ext FONT ROM support, Flash Ram, matrix external keypad and SD (anyway this is always useless in any board since they never work). 
It should support tft from 320x240 to 800x480.<br>
This library support the most popular 272x480 and 800x400, if you have any 640x480 or a 320x240 tell me and I will add the initializer in no time, I've decided to do not support it in the release simply because I never see a display with those dimensions in the market attached to RA8875 chip!<br>
This board use GPXIO 1 to turn on the backlight power supply so the library have the support for that.
It can work with 3V3 to 5V logic since it has onboard level converter
A little bit overpriced to me, also have a tft hanging around, connected with a supertiny zif connector it's not the beast deal.
I don't know if they have upgraded the board with a 74HC125 as they promised but I'm sure that they DO NOT KNOW (at the time I'm writing this) that RA chip needs SPIMode3!

***

"EastRising 5'' resistive touch":http://www.buydisplay.com/default/tft-5-inch-lcd-display-module-w-controller-board-serial-i2c-ra8875
!https://github.com/sumotoy/RA8875/blob/gh-pages/images/ER-TFTM050.JPG(EastRising5r)!
Selled by "BuyDisplay":http://www.buydisplay.com
This board it's pretty complete, have the tft, matrix keyscan accessible, sd card, external ROM FONT and Flash ROM support (optional), all communication protocols (but remember to specify wich one you want when you buy otherwise you will need to solder and desolder some tiny smd resistor!). If you buy the external font rom, it will be installed by manifacturer but if you get the Flash ROM for images it prolly arrive separated, do not install because you need to program it with your images before solder to the board!
Also you can choose supply from 3v3 to 5v but logic levels always remain at 3V3!!! To connect to arduino uno et similar you will need a **decent** level converter (not the shitty mosfet stuff from Adafruit/Sparkfun/chinese ebay that not work well at speed over 5Mhz), something like **74HC4050** for SPI and a I2C compatible 5V->3V3  of any type (even crappy Mosfet one will work at 400Khz).<br>
<b>There's another version of the 5" board at 800x480!</b>. This board lack of the internal 5V to 3V3 regulator so it works ONLY at 3V3! Leave open JP8 on this board (only this board!) mean disconnect the overall power supply to the entire board and will not work.
Another similar board with bigger display exists:
"800x480 version":http://www.buydisplay.com/default/5-inch-tft-lcd-module-800x480-display-w-controller-i2c-serial-spi
When you buy one of those board you'll need to choose the configuration so I give you some useful infos:

 * If you choose a 800x480 remember that you cannot use layers at 65K color! (the 0.70 let you use layers in 256 mode!)
 * Capacitive or Resistive touch? Well, depends of what you want to do! This library support resistive and capacitive based on FT chip.
 * Optional Font ROM? These rom are mainly specialized mainly for chinese/similar languages and need special support in library since some of them are 2 bytes or look at table based but I found useful for using the BOLD ASCII characters, they have different look.
 * Flash Memory chip? It's already supported by library. Unfortunatly you will need to program it before solder in the board. If you are not a champion in SMD soldering, forget it and use the useful SD card, slow but I'm study a way to speedup loading process.

Very good boards and very cheap...
Even this board lack of the 74hc125 for MISO and for all other SPI pins to isolate RAiO chip for compatibility with other SPI devices. This board have a curious problem with the SPI lines that are all pullups by resistors, also 2 condenser distort waveforms and can cause problems at high speed and limit compatibility with other SPI devices, there's a workaround (check Eastrising configuration in Wiki) but you need to desolder 3 resistors and 2 condensers, not a big trouble to do but check if you are able to do that!
Using the 74HC125 solution can help you a lot and you can leave this component soldered but probably you will have to slow down a bit the SPI frequency.


***

"EastRising 5'' capacitive touch":http://www.buydisplay.com/default/5-inch-tft-lcd-module-800x480-display-w-controller-i2c-serial-spi
!https://github.com/sumotoy/RA8875/blob/gh-pages/images/ER-TFTM050_2.JPG(EastRising5c)!
Selled by "BuyDisplay":http://www.buydisplay.com

***

"EastRising 7'' capacitive touch":http://www.buydisplay.com/default/7-inch-lcd-module-capacitive-touch-screen-panel-i2c-spi-serial
!https://github.com/sumotoy/RA8875/blob/gh-pages/images/ER-TFTM070.JPG(EastRising7)!
Selled by "BuyDisplay":http://www.buydisplay.com


***

"WaveShare 7" resistive/capacitive touch":http://www.wvshare.com/product/7inch-Resistive-Touch-LCD-C.htm
!https://github.com/sumotoy/RA8875/blob/gh-pages/images/east.jpg(WaveShare7)!<br>
<br>
<b>NOT RACCOMANDED - Actually NO SPI and weak support!</b><br>

This board looks similar to the EastRising one but no Font Chip or SPI Flash mounted, btw there's pads for soldering but I'm not sure if are connected, actually the infos online talk about 24 bit parallel or 8080 parallel only!

**BEWARE!** The protocol it's 'parallel' so NO SPI mode at the time I write this, this mean NO SUPPORT because my library works only (and forever) in SPI. I sent several email and they respond after one month, no SPI support so now it's official, **do not plan to use waveshare with this library**.<br>


