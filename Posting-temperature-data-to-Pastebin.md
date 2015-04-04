## Post temperature data to Pastebin

This code logs temperature data and posts it to Pastebin after the buffer size is reached. Unfortunately the usefulness of this code is limited by two factors: 
(1) a very small 90-byte buffer imposed by the wireless shield firmware, and 
(2) Pastebin's limits on the number of pastes per day (<25 per day for a free account).


**Parts:**
- an Arduino Uno and an [Arduino wireless shield](http://arduino.cc/en/Main/ArduinoWiFiShield) (an ethernet shield is shown in the image below, but I do indeed use the wireless shield)
- Updated wireless shield firmware or [Arduino software version 1.0.2](https://code.google.com/p/arduino/downloads/detail?name=arduino-1.0.2-windows.zip&can=2&q=). If you don't have updated firmware on your wireless shield, using the older software is a quick (but dubious) fix.
- a thermistor or temperature sensor (this example uses an [Adafruit sensor](https://learn.adafruit.com/thermistor/overview), but cheaper sensors [are available](https://www.sparkfun.com/products/250))



**Board setup:**

![plot?](https://raw.githubusercontent.com/troyhill/images/master/board.png "prototype board")

**Code:**
- [Temperature to Pastebin.ino](https://github.com/troyhill/arduino/blob/master/TemperatureToPastebin/TemperatureToPastebin.ino)


**Usage:**

Coming soon...


**Unsolved mysteries:**


Problems in the code that I'm working to solve. Send me a message if you have any insights!

- Arduino-derived pastes are limited to 90 characters. This appears to be due to a buffer limitation in the wireless shield firmware, based on [Arduino forums](http://forum.arduino.cc/index.php?topic=196030.0), [this technical note](http://mssystems.emscom.net/helpdesk/knowledgebase.php?article=51), and the absence of a similar limitation from other Pastebin APIs (such as my [R API](https://github.com/troyhill/Pastebin-API/wiki)).