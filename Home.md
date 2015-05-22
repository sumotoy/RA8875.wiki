Welcome to the RA8875 wiki!

Here's a list of Pros and Cons that will help you to decide if this if what you are looking for...

## PROS
* All drawing functions accellerated
* Internal font handling
* Many communication protocols
* Internal matrix keyscan support
* Internal resistive touch support
* External optional Font Rom support
* External SPI Flash for fast image reading support
* 256 CGRAM locations for custom simbols
* It uses his own RAM, not needed shadowing display in MCU
* Patterns support
* DMA support
* BTE fast graphic operation support
* Layers support (not for all resolutions!)
* Hardware scroll
* 800x480 support even with 8 bit MCU

## CONS
* Communication can be slow! remember that it's hardware accellerated so this doesn't mean slow display.
* Clumsy FLASH SPI chip access, you need to program the optional flash chip before solder it!
* At 800x480, 65K color --> NO Layer support.
* Faster with 8/16 bit instead SPI? Don't expect too much!
* Hardware Accellerated --> A lot of commands!
* No image-buffer support (at list I cannot find one), it uses chip internal image-buffer and write at pixel level big screen it's extremely slow so not usable for frame buffering or video, loading images from SD card, etc.
* Works in SPImode3 so it's prone to create problems with other SPI devices non SPImode3 on the same line.

In conclusion, this is an amazing chip for build interfaces even on slow MCU and relative big TFT, not possible with other solutions! Too bad that RAiO never fixed some hardware problems and added a way to use it as frame-buffer, if so it can be the absolute dominator!
