## Create a Pastebin Post from Arduino's Serial Monitor 

This is a simple implementation of a Pastebin API for Arduino. The code constructs an HTTP POST request from your inputs and returns the paste ID that's created. Unfortunately, the usefulness of this code is limited by two factors: (1) a 90-byte buffer imposed by the wireless shield firmware, and (2) Pastebin's limits on the number of pastes per day (<25 per day for a free account).

**Parts:**
- an Arduino Uno and an [Arduino wireless shield](http://arduino.cc/en/Main/ArduinoWiFiShield) (an ethernet shield is shown in the image below, but I do indeed use the wireless shield)
- Updated wireless shield firmware or [Arduino software version 1.0.2](https://code.google.com/p/arduino/downloads/detail?name=arduino-1.0.2-windows.zip&can=2&q=). If you don't have updated firmware on your wireless shield, using the older software is a quick (but dubious) fix.
- Wireless connection


**Board setup:**

No wiring necessary; just plug your USB connector into the combined Arduino/Wireless shield. 


**Code:**

[SerialToPastebin.ino](https://github.com/troyhill/arduino/blob/master/SerialToPastebin/SerialToPastebin.ino)


**Usage:**

- Connect to the Arduino using the USB connector
- Upload the [code](https://github.com/troyhill/arduino/blob/master/SerialToPastebin/SerialToPastebin.ino) to the Arduino
- Open a serial terminal, and get pasting!


**Problems:**


- Arduino-derived pastes are limited to 90 characters. This appears to be due to a buffer limitation in the wireless shield firmware, based on [Arduino forums](http://forum.arduino.cc/index.php?topic=196030.0), [this technical note](http://mssystems.emscom.net/helpdesk/knowledgebase.php?article=51), and the absence of a similar limitation from other Pastebin APIs (such as my [R API](https://github.com/troyhill/Pastebin-API/wiki)).

- The paste ID that's returned is from the previous iteration. Content posts without issue; I suspect this is due to poor use of pointers.