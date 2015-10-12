0.70b5 will be the 'gold' release, I expect most bug fixed and all features supported<br>
<b>RA8875 0.70b5 introduces many new features but also several changes in commands and procedures!</b><br>
<b>RA8875 0.70b11 introduces even more new features but also several changes in commands and procedures!</b><br>
This is a list of changed stuff and features:<br>

***

## The Changes (and adds on) 0.70b5:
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
- drawCircle **x0,y0** can use **CENTER**.
- fillCircle **x0,y0** can use **CENTER**.
- drawPolygon **cx,cy** can use **CENTER**.
- drawEllipse **xCenter,yCenter** can use **CENTER**.
- fillEllipse **xCenter,yCenter** can use **CENTER**.
- drawCurve **xCenter,yCenter** can use **CENTER**.
- fillCurve **xCenter,yCenter** can use **CENTER**.
- width() and height() now have an extra parameter, width(**true**),height(**true**) will return the _absolute value regardless rotation_.

***

## Bugs Fixed (so far):
- Fixed resitive TouchScreen bug (hardware related) that get stuck in several situations.
- Fixed SD pixel streaming to read images from SD card (see example).
- Fixed a tiny problem with brightness (now take count of the system speed).
- An hardware limitation of the RA8875 cannot track the font colors, the library fixed this limitation.
- The library take care of tracking cursor position without expensive SPI calls to the chip.
- Library now handle SPI calls well over limit of the RA8875 without drawbacks, a slowDown SPI routine will automatically slow down and rise up SPI speed as needed to ensure the faster SPI communication and together SPI transaction will ensure the max compatibility with other SPI devices.
- Fixed drawCurve and fillCurve issues when rotating.
- Fixed Font ROM issues, finally working. Added an example with ER3304_1 and ER3303_1.
- Fixed prinln for EXT fonts.
- Fixed INT font precise positioning plus support for variable width font.
- Fixed several issues with EXT Font rom parameters, now functions related works ONLY when EXT rom active.
- Fixed an issue with showUserChar and font scaling.
- Fixed a tiny issue with CGRAM fonts.
- Fixed a bug with ROM Fonts, there's no interline stored so I correctly handle new line as it should.

## The Changes (and adds on) 0.70b11:
- New optimized User Font Rendering engine, over 20 times faster.
- Added template & stepByStep wiki for converting fonts with lcd-image-converter.
- Changed font file scheme, now just one file and support PROGMEM for low memory cpu's.
- Added more fonts.
- Added initial support for many other CPU's (ESP, Chipkit, STM32).
- Text Rendered now correctly follows wrap rules.
- Fixed setFontScale(x,y), x and y scale was inverted (this can affect code that uses b10)
- Fixed a bug when scaling it's on with showUserChar
- Fixed a bug on println for render fonts.(this can affect code that uses b10)
- Updated many outdated examples.
- Tried to fix drawPixel and drawPixels color bug in 8bit mode (RA8875 hardware error).
- Command useLayers(false) re-enable 16bit bpp as well. 
- Introduced a color packer routine from 16bit to 8 bit.
 
***
## ToDo:
- Finishing KeyScan.
- Adding 2 byte text decoder (already have an initial support).
- Compressed font decoder (already started).

***

Before asking, please look at examples!<br>
Issue free? I'm triyng my best but this chip it's a 1/2 inc nightmare!<br>
If you find any issue or you have a solution to a problem please let me know and I will include a fix or your fix in the next release together with your name and my thanks!<br>
Just remember that changes has to be useful to all users, so avoid color defines or too complicated and almost never useful functions.<br>
