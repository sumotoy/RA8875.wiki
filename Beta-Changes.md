* 0.49b1:<s>Fixed 800x480 initialization</s>
* 0.49b7:Complete rebuilded touch screen stuff, now much easier and super easy to calibrate
(note: this version have different Touch Screen approach so commands changed! Examples where updated to reflect changes)
* 0.49b8:new command writeTo very useful for write to layers (1,2), pattern,cgram,cursor,etc. A great example of how using layers!
* 0.49b9:Fixed a silly error in display identifier that not enable GPIOx when adafruit stuff is used. Another attemp (I hope the last!) to get 800x480 initialization fixed.
* 0.49b10:Added support for user custom fonts and example.
* 0.49b11:Changed name for user char upload/show, custom font can be designed wide as needed, better example for that, officially fixed 800x480 compatibility and examples verified with arduino uno.
* 0.49b12:Added a softReset workaround if the rst pin is not used. Fixed bubbles example in AVR. Say ByeBye to useless command softReset();
* 0.51:First compatibility test with Energia IDE (stellaris,tiva,etc.) passed but not tested!
* 0.55:Tested and worked (all examples except SD) with **Stellaris** and **Energia 0013 IDE**. All examples now works with any MCU (stellaris included). Due recently changes in Arduino 1.0.6 IDE haved to change all examples.
* 0.60:Introduced compatibility if used width [PJRC Audio Board!](http://www.pjrc.com/store/teensy3_audio.html). <s>Still fixing this but plan to release fully compatible for next release in these days.</s> Tested and working really fast with PJRC Audio Board! I was able to visualize almost in realtime 238 bands from the fft with touch screen and 5x4 matrix switch support as well. Examples coming soon (only for Teensy3.x and Audio Board).
* 0.64:High optimizations for Teensy3, now uses DMA SPI and several drawing commands optimized. Not deeply tested btw.
* 0.65:Fix a typo for DUE (thanks for point me to this). Now compile with IDE 1.5.8 and DUE but still untested (wait for user feedbacks!).
* 0.66: Github app gived me some code sincronization problems so code online failed to update. The actual fix for DUE should works (Thanks DrewJaworskiRIS to point me this issue).
* 0.67:Added compatibility with Teensyduino 1.21b and IDE 1.6.x
* 0.68:Again changes for Teensyduino 1.22b, in theory it should work as is in Teensyduino 1.20.
* 0.69 (pre-release): A lot of changes, dropped useless alternative SPI pins config (can be easily done in setup),
corrected some errors in drawFastVLine,drawFastHLine,drawRect,fillRect,drawRoundRect,fillRoundRect, dropped hyperdrive since it's useless for a 6.6Mhz SPI,support for 16 bit transfer, starting support for alternate SPI1 for Teensy LC, etc. etc. This version has major changes so if you currently using an old version you probably have small differences.
If you have troubles the old version it's in the folder OldVersions.
* 0.69b2: Full 8 bit color support! This allow user with screen over 272*480 size to use layers!.
* 0.69b3: Small fixes.
* 0.69b4: (Probably) better 800x480 initialization (someone confirm, please!), fixed 640x480 compatibility.
* 0.69b5: RA8875 needs SPIMode3 and not SPIMode0, I've fixed this.
* 0.69b6: Another fix on 800x480 initialization sequence.
* 0.69b7: Dropped SPI speed bottleneck! Now I can reach the hardware limit of the chip (from 6.6Mhz to 21Mhz!) Thanks Christoph to point me to the SystemClock that I was think is the Xtal but at the end it's not!
* 0.69b8: Fixed some typo, rst pin not working with Teensy (now yes), cleaned up a little.
* 0.69b9:b8 was broken, b9 have many fixes and separate user settings file, still try to fix 8 bit layers on 800x480
* 0.69b10: text it's faster than ever, changed useLayer (now not needed to be called), rebuilded showCursors (now easier with 4 different cursors, check demo basicTextFunctions,fixed Triangle, faster SPI.
* 0.69b11: internal changes
* 0.69b12: changeMode function it's now automatic and will be private soon.
* 0.69b15: fixed several errors and added more functionalities by M.Sanderscock. Confirmed 800x480 works.
* 0.69b18: FIXED 8 BIT COLOR! fixed sleep sequence, added a couple of functions.
* 0.69b19: Fixed a couple of examples, memoryClear now works as it should.
* 0.69b21: All rotation issues seems fixed!!! You can run any example in any rotation mode, no issues.
* 0.69b22: fixed println in portrait, fixed getCursor in portrait
* 0.69b23: fixed scroll in portrait mode plus other small things...
* 0.69b24: fixed clearScreen functionality,added getActiveWindow,some other fixes.
* 0.69b25: faster text/graphic change, support the capacitive touchscreen based on FT5206, included gesture.
* 0.69b26: Now can succesfully send block of pixels fast!Added conversion from 24 bit to 16 bit.
* 0.69b27: Font rendering alpha test included (plus several test fonts). It's an alpha so don't complain.
* 0.69b28: Faster font rendering, use rows instead pixels.
* 0.69b29: Minor changes, added scale to the font rendering (that it's still an early alpha!).
* 0.69b30: All examples reordered, faster drawing thanks to better color management.
* 0.69b31: Fixed Adafruit backlight issue, added htmlTo565 color conversion, better FT chip initialization
* 0.69b32: Lot of changes, better text handle, added 'CENTER' to setCursor, fixed a lot of stuff, speedups
* 0.69b34: Working SD examples, Added a pull req, fixed DUE issue.
* 0.69b35: Lot of bugs fixed! Fixed an important issue with circle (RA8875 bug)
* 0.69b36: Fixed resistive touch issues, fixed a bug in RA8875 that prevent correct reading of Touch coordinates at more than 10Mhz SPI

***

<b>RA8875 0.70b5 introduces many new features but also several changes in commands!</b><br>
This is a list of changed stuff and features:<br>

- Massive changes at the **TouchScreen routines**, now capacitive and resistive can use ISR or digitalRead with maximum flexibility so you can switch easily display without have to write again a lot of code.
- **User external Fonts now integrated with the text commands** of the RA8875. You can now use print,write,setCursor,getCursor,setFontScale,setInterline,setFontColor with external user defined fonts and select an external font has been integrated in setFont command (see examples). User extenal fonts can benefit of the new setCursor(x,y,CENTER) and setCursor(CENTER,CENTER) and println commands!
- **Removed INT pin from instances**, this has been necessary since there's a new routine that handle INT attachment of the RA8875 that can used for many purposes, watch examples and wiki so see the changes in the instances.
- Most examples has been changed to reflect new commands.
- Added **drawLineAngle** in 2 forms, now create round Gauges was never so easy (see example)
- Added **drawQuad** and **fillQuad** to create quadrilaters (filled or not), a must have for 3D.
- Added **drawPolygon** to create polygons from 3 vertices to circles with rotation.
- Added **drawArc**, a very complex command that can create nice looking Gauges in a snap.
- Added **drawMesh** for create points of meshes.
- **Changed userSettings**, now easier.
- drawCircle x0,y0 can use CENTER.
- fillCircle x0,y0 can use CENTER.
- drawPolygon cx,cy can use CENTER.
- drawEllipse xCenter,yCenter can use CENTER.
- fillEllipse xCenter,yCenter can use CENTER.
- drawCurve xCenter,yCenter can use CENTER.
- fillCurve xCenter,yCenter can use CENTER.
- width() and height() now have an extra parameter, width(true),height(true) will return the absolute value regardless rotation.

**The 0.70b5 introduces also a lot of fixes.**<br>

- Fixed resitive TouchScreen bug (hardware related) that get stuck in several situations.
- Fixed SD pixel streaming to read images from SD card (see example).
- Fixed a problem with brightness (now take count of the system speed).
- An hardware limitation of the RA8875 cannot track the font colors, the library fixed this limitation.
- The library take care of tracking cursor position without expensive SPI calls to the chip.
- Library now handle SPI calls well over limit of the RA8875 without drawbacks, a slowDown SPI routine will automatically slow down and rise up SPI speed as needed to ensure the faster SPI communication and together SPI transaction will ensure the max compatibility with other SPI devices.
- Fixed drawCurve and fillCurve issues when rotating.
- Fixed EXT Font Rom issues, was not working for most ROM, now yes.
- Fixed prinln for EXT fonts.
- Fixed INT font precise positioning plus support for variable width font.
- Fixed several issues with EXT Font rom parameters, now functions related works ONLY when EXT rom active.
- Lot of small fixes, many routines has been changed internally.

***

I'm doing my best to get the most of this chip but it's a big work, as you can see it has a lot of hardware issues and documentation rarely help so I have literally spend weeks to fix issues and get everything woks as should do. I'm the first user of these libraries, I have developed to use with my projects so I need that everithing works as expected.
If you find any issue (or better) a solution to a problem please let me know and I will include a fix or your fix in the next release together with your name and my thanks!
Just remember that changes has to be useful to all users, so avoid color defines or too complicated and almost never useful functions.<br>
<b>0.70b5 will be released really soon!</b>
