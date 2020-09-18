Hey all, I was wondering what programmers/tools you guys use to read and write the flash chips.

I use those cheap AVR ISP things you can buy from Aliexpress (but converted it to 3.3v). They're pretty useful if you flash another piece of firmware on it called usbASP. I had to modify the firmware for it to change the pin layout a bit, but I attached the modified firmware files so you don't have to.
They are compiled for an ATMEGA88, which is the chip those USB ISP things use. 

Then I use the ASProgrammer program to extract the firmware from the flash chip. There's a picture included in the ZIP file on how to hook it up.
No need to desolder the flash chip, just pull the RESET pin on the BK8000L to GND while reading/writing the flash. (The flash interface pins on the BK8000L will go high-Z state, meaning there's virtually nothing connected to it.)

Link: https://aliexpress.com/item/4000026528354.html **(Be sure to convert it to 3.3 volts using a AMS1117-3.3 for instance)**

If you have a spare Arduino or something laying around, you can use the ArduinoISP sketch to program the AVR ISP with AVRdude, which is included in the Arduino IDE.

Picture of modified programmer is also attached. Red one is modified, blue hasn't been modified. Note the small 1117 chip which I soldered on. If you decide to do this also, **follow the lines to the small trace marked as 'C' and cut it with a knife or something.**

That's all for now. If you have any questions, please feel free to comment and I'll get back to you ASAP.

Link to attachments, Google wouldn't let me post them here: https://drive.google.com/file/d/17KOxA02-VBc9mb8Z1eurEa_LWt0dqEWO/view?usp=sharing

By: Jordy<jrigvd1995@gmail.com>
Public link: https://groups.google.com/g/bk8000l/c/a4qP5P-NnGE**
***
**
***
****