Buydisplay offer to send the display already configured for use with SPI but if you need to do yourself here's.

***

**Jumper settings:**

* J1:  closed
* J2:  closed
* J3:  closed
* J4:  closed
* J5:  closed
* J6:  closed
* J7:  open
* J8:  closed (5V)
* J9:  open
* J10: closed
* J11: open
* J12: closed
* J13: open
* J14: closed
* J15: open
* J16: closed

***

**Resistor settings:**

In standard card you will find 3 x 0Ohm resistors (jumpers) in R1,R2 and R3. To use SPI you will need to replace all 3 resistors with 3 x 4K7 (accordly datasheet). This is quite trick since space it's really small and you will need a tiny solder and if you have shacking hands forget it. I don't have 3 SMD resistors so I managed to use 3 small 4K7 passtrough hole resistors (picture pretty soon).

The resistor from R4 to R8 should be mounted if you will plan to use the keyboard matrix feature of the RA8875.
