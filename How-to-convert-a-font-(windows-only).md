From version 0.70b11 the RA8875 library use a brand new font rendering engine highly optimized for rendering any type of font but for use within library you need to convert first!<br>
I'm using **lcd-image-converter** http://www.riuson.com/lcd-image-converter/download , you can get the last one beta, download and put in your computer.<br>
Then you need a special file I provid here, **sumotoy_font.tmpl** , put inside the lcd-image-converter folder.<br>

![screen 1](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/0.jpg)

Now we start... Launch application, click font<br>
![screen 2](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/1.jpg)

Give the font a right nime (no spaces, strange chars, do not start with a number, etc.)
![screen 3](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/2.jpg)

Now select a font...
![screen 4](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/3.jpg)

Select basic latin...
![screen 5](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/4.jpg)

Font will be displayed, check if all font are rendered, if NOT erased from the bottom the chars that are not displayed (it will use resources for nothing)
![screen 6](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/5.jpg)
Note that selecting BIG fonts will use a lot of resources! You better choose only the chars you really need if you can!

Now click OK
![screen 7](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/6.jpg)
Before start to modify fonts (in this program you can) you need to set template first...

Go to **Options->Conversion**, select **Templates** and select the file **sumotoy_font.tmpl** as show
![screen 8](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/7.jpg)
You should also select from the preset menu '**Monocrome**'

Now go to tab **Prepare** and set as showed...
![screen 9](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/8.jpg)

Now go to tab **Matrix**, should be like this...
![screen 10](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/9.jpg)

Tab **Reordering** should be like this...
![screen 11](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/10.jpg)

Tab **Image**...
![screen 12](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/11.jpg)

...And Tab **Font**...
![screen 13](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/12.jpg)

Now **close window**, you will be asked to save. Before this you can also save the preset so it remain stored between any version of the program
![screen 14](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/13.jpg)

For saving even more data, you can go in **Font->Optimize weight..** menu
![screen 15](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/14.jpg)
Scroll the window and check if you can trim up and down some pixel, library render engine has been optimized to detect blank lines but every line occupy space so better avoid.

Finally you can save the new font file in your font directory, **file->Convert**
![screen 16](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/15.jpg)
Please NOTE, the first time you setup the program (and choosed the custom template) it's VERY IMPORTANT you first save the font, close the program and reopen font, this because the program doesn't accept the template file immediately but it load during startup!

So to save the font file for future manipulations select **file->Save as...**
![screen 1](https://github.com/sumotoy/RA8875/blob/gh-pages/images/font_conv/16.jpg)

It's look long but remember that you DON'T need all steps for every font! This is just the setup, conversion menu has to be set once only so for successive font you just need open font, trim space and convert!
...continue
 