Welcome to the RA8875 wiki!

Here's alist of Pros and Cons that will help you to decide if this if what you are looking for...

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
* Max 800x480 support

## CONS
* Communication can be slow! remember that it's hardware accellerated so this doesn't mean slow display.
* Image loading slow. Can be fast with external SPI flash but still not tried.
* Not suitbable for frame buffering, forget using it for video.
* Clumsy flash SPI access, you need to program the optional chip before solder!
* At 800x480, 65K color no Layer support.
* Faster with 8/16 bit instead SPI? Don't expect too much!
* Hardware Accellerated --> A lot of commands!

In conclusion, this is a phenomenal chip for build interfaces even on slow MCU and relative big TFT, not possible with other solutions!
