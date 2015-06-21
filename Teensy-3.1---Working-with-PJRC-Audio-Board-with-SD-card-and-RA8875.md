**You will need:**

-  Teensy 3.1
-  RA8875 drived display configured in SPI mode
-  PJRC Audio Board https://www.pjrc.com/store/teensy3_audio.html
-  10K resistor (for the SPI devices compatibility board, see wiki)
-  100nF polyester capacitor (for the SPI devices compatibility board, see wiki)
-  74HC125 (for the SPI devices compatibility board, see wiki)
-  If you have the EASTRISING display you will need to get rid of the pullup resistors and condensers on the SPI lines that interfere with other SPI devices (no external workaround it's possible, sorry), see wiki.
-  probably an external 5v source for drive the display since it use quite a lot current.

I've succesfully connected a BuyDisplay 480x272 with a Teensy 3.1 and the Audio Board from PJRC and get everithing working.
First you will need to **fix all the SPI compatibility issues** of the RA8875 chip:
https://github.com/sumotoy/RA8875/wiki/Fix-compatibility-with-other-SPI-devices<br>
<u>Note that a better SPI fix solution it's in develop in these days! So better wait...</u><br>

Now, audio board uses a lot of pin from Teensy, expecially the standard SPI pins so you will need to setup the alternative SCLK and MOSI pins.
Unfortunatly not all SPI drived library are able to accept alternative SCLK and MOSI (for example SdFat from Bill Greyman actually NOT unless you choose to use software SPI) and it's high raccomand that library it's _SPI transaction compatible_.

![SPI audio fix](https://github.com/sumotoy/RA8875/blob/gh-pages/images/TeensyAdapter_audioboard.png)

**We start to include the libraries needed:**
```
#include <Audio.h>
#include <Wire.h>
#include <SPI.h>
#include <SD.h>
#include <RA8875.h>
```
**Then we define the pins we want to use:**
```
#define RA_CS      2  //RA8875 CS pin
#define RA_INT     3  //RA8875 INT pin for resistive Touch screen (if used)
#define SD_CS      10 //The hardware connected CS pin for SD card (if used)
#define MEM_CS     6  //The hardware connected CS pin for optional SPI Flash chip (if used)
```
**Now we need to instantiate the RA8875 library:**
```
RA8875 tft = RA8875(RA_CS,255,7,14);
```
**Create some audio components:**
```
AudioInputI2S              audioInput;         // audio shield: mic or line-in
AudioSynthWaveformSine     sinewave;
AudioAnalyzeFFT1024        myFFT;
AudioOutputI2S             audioOutput;        // audio shield: headphones & line-out
AudioControlSGTL5000       audioShield;
//this depends of what you want to do so it's just an example
```
**And now the setup:**
```
void setup() {
  Serial.begin(9600);
//while (!Serial) ;
  delay(50);
  SPI.setMOSI(7);  // Audio shield has MOSI on pin 7
  SPI.setSCK(14);  // Audio shield has SCK on pin 14
  // AudioMemory(12); //this for audio card
  // audioShield.enable();
  // audioShield.inputSelect(myInput);
  // audioShield.volume(0.5);
  // audioShield.inputLevel(0.9);
  //Now init the SD card! comment all this if not needed
  if (!(SD.begin(SD_CS))) {
    while (1) {
      Serial.println("Unable to access the SD card");
      delay(500);
    }
  } 
  else {
    Serial.println("SD card ok");
  }

  tft.begin(RA8875_480x272);//time to init display!
  
  //more audio stuff here....
}
```

**Then you will set something in loop:**
```
void loop(){
//bla bla...
}
```
Check in the examples for Teensy FFT and feel free to experiment with it!


