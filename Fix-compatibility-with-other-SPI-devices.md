**Update 05/04/2015**<br>
This chip needs **SPImode3** so the SCLK and MOSI starts HIGH, this is prolly why Eastrising soldered some pullup resistors. Even now I will suggest to get out any pullup resistor and because the SPIMode3 this chip will not live happy with other SPI devices that uses other SPI modes in the same line. The only solution it's isolate trough a buffer completely and together SPI transaction I'm sure this issue will be solved.<br>
<u>Below there's a solution I found before I discovered the SPIMode3 of this chip so wait for a better proposal, I'm sure to post a better solution in these days</u>.<br><br>

RA8875 has a well know bug in the MISO output, it should remain high impedance after chip sent data but it doesn't so will interfere with other SPI devices. To fix this you'll need to force high-impedance the MISO out when inactive and to do that you will need an external circuit.
Follow the schematics to solve both issue, you will need just a 74HC125, a 10K resistor and a polyester condenser.<br>
If you avoid this fix you will not able to work with multiple SPI devices on the same bus! You may have SD inited but RA8875, the opposite or both not working! But if you want only the display connected to the SPI buf you can ignore this fix.<br>

![SPI fix](https://github.com/sumotoy/RA8875/blob/master/documentation/fixBuydisplayOk.jpg)

The author of this solution it's Paul Stoffregen, the autor of Teensy.