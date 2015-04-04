## Create a Pastebin Post from Arduino's Serial Monitor 

This is a simple implementation of a Pastebin API for Arduino. The code constructs an HTTP POST request from your inputs and returns the paste ID that's created. Unfortunately, the usefulness of this code is limited by two factors: (1) a 64-byte serial receive buffer, and (2) Pastebin's limits on the number of pastes per day (<25 per day for a free account).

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

- If the 64-byte (or 63 input character) receive buffer on the serial monitor is problematic for you, I would very hesitantly suggest experimenting with the buffer size by modifying the file that defines it. This file is in the file "HardwareSerial.cpp" in your Arduino install directory (....\Arduino-1.x.x\hardware\arduino\cores\arduino\HardwareSerial.cpp). Look for the line that says "#define SERIAL_BUFFER_SIZE 64". Before you change this buffer, please note that it may exist for a purpose, likely related to the smooth functioning of your Arduino. **Changing the buffer may cause errors that are difficult to detect and debug, so I cannot recommend expanding the buffer.** 


- If you do expand the buffer, there's no purpose in making it larger than 91 bytes (equivalent to 90 input characters). The reason is that packets sent over the wireless shield are limited to 100 bytes, which with headers is about 90 characters of actual text. This buffer limitation appears baked into the wireless shield firmware, based on [Arduino forums](http://forum.arduino.cc/index.php?topic=196030.0), [this technical note](http://mssystems.emscom.net/helpdesk/knowledgebase.php?article=51), and the absence of a similar limitation from other Pastebin APIs (such as my [R API](https://github.com/troyhill/Pastebin-API/wiki)).

- The paste ID that's returned is from the previous iteration. Content posts without issue; I suspect this is due to poor use of pointers.