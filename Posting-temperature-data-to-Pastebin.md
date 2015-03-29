## Post temperature data to Pastebin


**Parts:**
- an Arduino Uno and an [Arduino wireless shield](http://arduino.cc/en/Main/ArduinoWiFiShield) (an ethernet shield is shown in the image below, but I do indeed use the wireless shield)
- Updated wireless shield firmware or [Arduino software version 1.0.2](https://code.google.com/p/arduino/downloads/detail?name=arduino-1.0.2-windows.zip&can=2&q=). If you don't have updated firmware on your wireless shield, using the older software is a quick (but dubious) fix.
- a thermistor or temperature sensor (this example uses an [Adafruit sensor](https://learn.adafruit.com/thermistor/overview), but cheaper sensors [are available](https://www.sparkfun.com/products/250))



**Board setup:**

![plot?](https://raw.githubusercontent.com/troyhill/images/master/board.png "prototype board")

**Code:**
- [Temperature to Pastebin.ino](https://github.com/troyhill/arduino/blob/master/TemperatureToPastebin.ino)


**Usage:**

Coming soon...


**Unsolved mysteries:**


Problems in the code that I'm working to solve. Send me a message if you have any insights!

- Arduino-derived pastes appear to be limited to ~90 characters. 

   The [R API](https://github.com/troyhill/Pastebin-API/blob/master/R/pbPost.R) does not have this limitation, which makes me suspect it is an issue with my Arduino code or perhaps a buffer size constraint.