The easiest way to flash binary files into your ESP8266/ ESP32 board is to use official utility from Espressif Systems (try to find it here: https://www.espressif.com/en/support/download/other-tools?keys=Flash+Download+Tools )

This method is useful when you don't  want to build firmware from source files and configure build environment.

# ESP32
I recommend to "Erase" flash for first time. 

After that you can flash bootloader (if not flashed your board before) and released firmware (attached as assets for each release).

Use offset "0" for bootloader and offset "10000" for firmware.

See screenshot below for example:
![](images/esp32-flash-download-tool.png)