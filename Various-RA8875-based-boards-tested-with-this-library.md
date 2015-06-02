"Adafruit RA8875 Driver Board for 40-pin TFT Touch Displays":http://www.adafruit.com/products/1590
!http://www.adafruit.com/images/970x728/1590-08.jpg(adafruit)!
This board doesn't have any TFT, you should provide yourself. It's a simple board with RA8875 and a level converter (74HC4050) plus other some accessory component, it has the resistive touch-screen connectors and works only in SPI, doesn't have Ext FONT ROM support, Flash Ram, matrix external keypad and SD (anyway this is always useless in any board since they never work). 
It should support tft from 320x240 to 800x480.
This board use GPXIO 1 to turn on the backlight power supply so the library have the support for that.
It can work with 3V3 to 5V logic since it has onboard level converter
A little bit overpriced to me, also have a tft hanging around, connected with a supertiny zif connector it's not the beast deal.
I don't know if they have upgraded the board with a 74HC125 as they promised but I'm sure that they DO NOT KNOW (at the time I'm writing this) that RA chip needs SPIMode3!

***

"EastRising 5'' resistive/capacitive touch":http://www.buydisplay.com/default/tft-5-inch-lcd-display-module-w-controller-board-serial-i2c-ra8875
!https://github.com/sumotoy/RA8875/blob/master/documentation/board.JPG(EastRising5)!
Selled by "BuyDisplay":http://www.buydisplay.com
This board it's pretty complete, have the tft, matrix keyscan accessible, sd card, external ROM FONT and Flash ROM support (optional), all communication protocols (but remember to specify wich one you want when you buy otherwise you will need to solder and desolder some tiny smd resistor!). If you buy the external font rom, it will be installed by manifacturer but if you get the Flash ROM for images it prolly arrive separated, do not install because you need to program it with your images before solder to the board!
Also you can choose supply from 3v3 to 5v but logic levels always remain at 3V3!!! To connect to arduino uno et similar you will need a **decent** level converter (not the shitty mosfet stuff from Adafruit/Sparkfun/chinese ebay that not work well at speed over 5Mhz), something like **74HC4050** for SPI and a I2C compatible 5V->3V3  of any type (even crappy Mosfet one will work at 400Khz).
Another similar board with bigger display exists:
"800x480 version":http://www.buydisplay.com/default/5-inch-tft-lcd-module-800x480-display-w-controller-i2c-serial-spi
When you buy one of those board you'll need to choose the configuration so I give you some useful infos:

 * If you choose a 800x480 remember that you cannot use layers at 65K color! (the 0.70 let you use layers in 256 mode!)
 * Capacitive or Resistive touch? Well, depends of what you want to do! This library support resistive and capacitive based on FT chip.
 * Optional Font ROM? These rom are mainly specialized mainly for chinese/similar languages and need special support in library since some of them are 2 bytes or look at table based but I found useful for using the BOLD ASCII characters, they have different look.
 * Flash Memory chip? It's already supported by library. Unfortunatly you will need to program it before solder in the board. If you are not a champion in SMD soldering, forget it and use the useful SD card, slow but I'm study a way to speedup loading process.

Very good boards and very cheap...
Even this board lack of the 74hc125 for MISO <s>and for all other SPI pins to isolate RAiO chip for compatibility with other SPI devices.</s> This board have a serious problem in the SPI lines that are all pullups by resistors, also 2 condenser distort waveforms and can cause problems at high speed and limit compatibility with other SPI devices, there's a workaround (check Eastrising configuration in Wiki) but you need to desolder 3 resistors and 2 condensers, not a big deal to do that but check if you are able to do that!
Using the 74HC125 solution can help you a lot and you can leave this component soldered but probably you will have to slow down a bit the SPI frequency.


***

"WaveShare 7" resistive/capacitive touch":http://www.wvshare.com/product/7inch-Resistive-Touch-LCD-C.htm
!http://www.wvshare.com/img/preview/7inch-Resistive-Touch-LCD-C_l.jpg(WaveShare7)!

This board looks similar to the EastRising one but no Font Chip or SPI Flash mounted, btw there's pads for soldering but I'm not sure if are connected. By a quick look to schematics the circuit looks pretty same
the RAiO datasheet one so basically 16/8 bit or Serial interface, only 3V3 level and supply.
I never tested but should be working (**if you are able to force it working in SPI mode!**), actually the infos online talk about 24 bit parallel or 8080 parallel only!
A capacitive touch version also exists, if you plan to use it remember to remove comment to USE_EXTERNALTOUCH
in library and provide one compatible since it uses a chip that I do not support yet.
For sure it has the non-tristate hardware problem easy to solve (see wiki) but I have not any informations if it has the same pullup resistor problem of the Eastrising one and needs the 74HC125 as well for SPI compatibility with other SPI devices.<br><br>

### BEWARE! Wavesharing have almost non existing datasheet, the only info about protocol it's 'parallel' so NO SPI mode at the time I write this, this mean NO SUPPORT because my library works only (and forever) in SPI. I'm not receiving any infos from them, I hope that I will get soon some useful infos or I will forced to do not raccomand their products since support it's almost non existant.<br>

