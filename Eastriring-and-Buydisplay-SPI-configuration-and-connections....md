Buydisplay offer to send the display already configured for use with SPI but if you need to do yourself here's.

***

**Jumper settings:**

1. J1:  closed
2. J2:  closed
3. J3:  closed
4. J4:  closed
5. J5:  closed
6. J6:  closed
7. J7:  open
8. J8:  closed (5V)
9. J9:  open
10. J10: closed
11. J11: open
12. J12: closed
13. J13: open
14. J14: closed
15. J15: open
16. J16: closed

***

**Resistor settings:**
In standard card you will find 3 x 0Ohm resistors (jumpers) in R1,R2 and R3. To use SPI you will need to replace
all 3 resistors with 3 x 4K7 (accordly datasheet). This is quite trick since space it's really small and you will need a tiny solder and if you have shacking hands forget it. I don't have 3 SMD resistors so I managed to use 3 small 4K7 passtrough hole resistors (picture pretty soon).

The resistor from R4 to R8 should be mounted if you will plan to use the keyboard matrix feature of the RA8875.
