**Introduction**<br><br>
Connecting other SPI devices can be problematic when you are using High Speed SPI and chip with hardware bug like RA8875, you will need the help of some simple electronics. I got many headaches with RA8875 when I've tried to use an SD card in SPI, I've got any type of mulfunctions, from garbage and screen freeze to both devices not working at all. The reasons are many, RA8875 has a bug in MISO pin that doesn't work as tristate as it should be and remain high, the chip works as SPImode3 so the SCLK and MOSI are HIGH, the I/O of the RA8875 are weak so are prone to receive tons of interferences and so on... To be honest I never plan to get images from an SD card but get many frustrated because this is a very good example of the common problems I can have in the future. The Paul Stoffregen solution for MISO not worked well with the SD card, the SCLK also interfere, so I have to isolated completely the display when it's CS it's HIGH to leave the SD card free to communicate with MCU. The circuit below help to reach this...<br><br>


**A solution for Teensy 3, Teensy 3.1 and Teensy LC (and probably DUE)**<br>
Apart the MISO bug discovered by Paul Stoffregen, this display uses SPImode3 so the SCLK and MOSI are HIGH during work cycle. The RA8875 MISO signal it's weak and not tolerate long cables so to isolate the display from other SPI devices on the same line a circuit below it's needed. The Condenser it's a polyester and can be between 0.1uF to 0.68uF, any voltage, it's used just for decoupling. The 74HC125 it's a driver/buffer and all the display SPI lines can flow to the RA8875 only when display CS it's LOW, when high all lines goes high impedance but CS remain HIGH so the display input are disabled<br>

![SPI fix](https://github.com/sumotoy/RA8875/blob/master/documentation/TeensyAdapter_schem3.png)

**Connecting a SD holder...**<br><br>
**I do NOT raccomand** use the Eastrising SD holder, the cable are too long! I will also DO NOT RACCOMAND to use most chinese cheap SD holder on Ebay, they use a level converter chip and resistors that force you to use the SD card at low speed and can interfere with TFT signals.<br>
Instead you can build yourself an SD holder like this one:<br>
https://forum.pjrc.com/threads/16758-Teensy-3-MicroSD-guide?p=56149&viewfull=1#post56149<br>
and place VERY NEAR your Teensy so you can use high speed SPI without interferences, believe me, it's simple but really effective and far better than most SD holder I've seen around!<br>
I have also noticed that SCLK out of pin 13 of Teensy it's little weak (probably due led) so you can use another port of the buffer (with enable connected to ground) to increase the signal strenght as below.<br>
Btw if you connect the SD holder VERY NEAR Teensy you will not need this extra port so you can connect directly SCLK pin 13 o Teensy to SCLK of the SD card.<br>
The 74HC125 should aslo placed very near Teensy to keep SPI shorter as possible, in this way the RA8875 will use separated buffered lines and will not interfere with SD card and other devices.


![SPI fixV2](https://github.com/sumotoy/RA8875/blob/master/documentation/TeensyAdapter_schem2.png)<br>

**Solution for 8bit arduinos...**<br><br>
Probably you will not need any of those circuits for your UNO but a simple level-converter (like 4050).<br>
UNO and other 8 bit processors works at 5v and SPI it's far slower than 32 bit micro, this in combination with the level converter will probably fix the problem.