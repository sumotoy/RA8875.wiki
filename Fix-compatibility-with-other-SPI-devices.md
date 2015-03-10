The BuyDisplay line has for sure this issue, I don't know the Adafruit one but if you have compatibility problems with SD you should use this solution that works.
Originally Paul Stoffregen discover that some chip doesn't handle correctly MISO output that should be tristate (when inactive should remain high impedance to allow the other MISO from different devices connected to correctly send data). RA8875 has an hardware bug and need a tristate buffer.
I discover recently that SCLK have a similar issue but not as miso, when display is inactive the SCLK it's pulldown so it interfere with other devices!
Follow the schematics to solve both issue, you will need just a 74HC125, a 10K resistor and a polyester condenser.

![SPI fix](https://github.com/sumotoy/RA8875/blob/master/documentation/fixBuydisplay.jpg)