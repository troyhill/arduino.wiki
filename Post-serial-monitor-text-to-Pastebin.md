## Create a Pastebin Post from Arduino's Serial Monitor 

This is a simple setup for testing and developing the Pastebin API functionality. The code constructs an HTTP POST request from your inputs and returns the paste ID that's created. 

**Parts:**
- an Arduino Uno and an [Arduino wireless shield](http://arduino.cc/en/Main/ArduinoWiFiShield) (an ethernet shield is shown in the image below, but I do indeed use the wireless shield)
- Updated wireless shield firmware or [Arduino software version 1.0.2](https://code.google.com/p/arduino/downloads/detail?name=arduino-1.0.2-windows.zip&can=2&q=). If you don't have updated firmware on your wireless shield, using the older software is a quick (but dubious) fix.
- Wireless connection


**Board setup:**

No wiring necessary; just plug your USB connector into the combined Arduino/Wireless shield. 


**Code:**
[SerialToPastebin.ino](https://github.com/troyhill/arduino/blob/master/SerialToPastebin.ino)


**Usage:**

- Connect to the Arduino using the USB connector
- Upload the [code](https://github.com/troyhill/arduino/blob/master/SerialToPastebin.ino) to the Arduino
- Open a serial terminal, and get pasting!


**Unsolved mysteries:**

These are problems in the code that I'm working to solve. Send me a message if you have any insights!

- Arduino-derived pastes are limited to a small number of characters. This limitation appears to be imposed on the Arduino side of this setup (the R API does not have the same limitation), perhaps a serial communication issue.

- The paste ID that's returned is from the previous iteration. Content posts without issue; I suspect this is due to poor consideration of scoping or bad use of pointers, and reflects my position on the Arduino/C++ learning curve. 