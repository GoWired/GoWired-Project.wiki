Default IDE to use with GetWired modules is Arduino IDE. Before you will be able to start, it is important to make some preparations.

## Installing IDE
Visit [arduino website](https://www.arduino.cc/en/software), download and install the latest version of Arduino IDE.

## Adding necessary libraries
For GetWired software to compile, you need some libraries. Here is a complete list:
- [MySensors](https://github.com/mysensors/MySensors)
- [UIPEthernet](https://github.com/UIPEthernet/UIPEthernet)
- DHTlib - just download the Arduino library from [here](https://github.com/RobTillaart/Arduino)
- [Arduino-SHT](https://github.com/Sensirion/arduino-sht)
- [PCF8574/PCF8575](https://github.com/skywodd/pcf8574_arduino_library)

## Adding boards
To flash firmware to GetWired modules we recommend to add [MiniCore](https://github.com/MCUdude/MiniCore) package to your Arduino IDE. Before flashing make sure the board setting in your IDE are as follows:
- Board: ATmega328
- Clock: 8 MHz external
- Compiler LTO: LTO enabled (especially important for GetWired Ethernet Gateway)
- Variant: 328PB

## Setting up USBasp v2.0 programmer
If you are a Windows user, you will also have to install some additional software for the GetWired programmer. For both software and instructions, visit [this](https://www.fischl.de/usbasp/) website.

## Important remark
Always make sure to use the latest versions of all the above mentioned software, unless specified otherwise.