Welcome to GoWired Project wiki! Below you will find some useful information which will help you making your own wired home automation network with GoWired modules. Home page contains an abbreviation of information present on the ‘main’ page and it is meant to be used as an expanded table of contents to make the wiki more easy-to-use.

![Gateway + modules](https://github.com/GoWired/GoWired-Project/blob/master/Images/image.png)

## GoWired basics
GoWired is an open source (software + partially hardware) project providing an affordable and easy to use solution for WIRED home automation. For some basic information have a look [here](https://github.com/GoWired/GoWired-Project/wiki/main#GoWired-basics).

## GoWired features
GoWired modules and software functionalities:

- [FOTW firmware updates](https://github.com/GoWired/GoWired-Project/wiki/main#FOTW)
- [AVR watchdog](https://github.com/GoWired/GoWired-Project/wiki/main#WDT)
- [Plug&Play compatibility with Home Assistant](https://github.com/GoWired/GoWired-Project/wiki/main#Home-Assistant-compatibility)
- [Built-in sensors](https://github.com/GoWired/GoWired-Project/wiki/main#Built-in-sensors)
- [Thermal & electrical software fuses](https://github.com/GoWired/GoWired-Project/wiki/main#Software-fuses)
- [Inputs: short press, long press, debounce, inverted logic for NC inputs](https://github.com/GoWired/GoWired-Project/wiki/main#Inputs)
- [Features of LED dimmers](https://github.com/GoWired/GoWired-Project/wiki/main#Dimmers-features)
- [Features of Blinds & shutters](https://github.com/GoWired/GoWired-Project/wiki/main#Shutters-handling)
- [Features of Gateways](https://github.com/GoWired/GoWired-Project/wiki/main#Gateway-software)

- [Features of 8RelayDin Shield](https://github.com/GoWired/GoWired-Project/wiki/main#8RelayDin-software)
- [Features of Heating Controller](https://github.com/GoWired/GoWired-Project/wiki/main#Heating-Controller-software)

## GoWired hardware
GoWired hardware has a modular architecture. Excluding gateways, there is always a shield coupled with a programmable board capable of communication, with is referred to as MCU module. Both shields and MCUs can have specific purpose, eg. in-wall installation, switchboard installation, touch buttons. Some of GoWired modules took part in a [crowdfunding campaign](https://www.crowdsupply.com/domatic/getwired) and are still available to buy at [Mouser](https://www2.mouser.com/Search/Refine?Keyword=getwired).

### GoWired MCUs
MCU boards features a uC unit, communication transceiver, EEPROM memory, connectors and some other peripherals such as power circuits or ESD protection elements. Their role is clear: to use  peripherals available on-board (inputs) and on shields (sensors, inputs and outputs) and to communicate with the outside world.
- [GoWired MCU](https://github.com/GoWired/GoWired-Project/wiki/main#GoWired-MCU)
- [GoWired MCU v2](https://github.com/GoWired/GoWired-Project/wiki/main#GoWired-MCU-v2)
- [GoWired MCU CAN](https://github.com/GoWired/GoWired-Project/wiki/main#GoWired-MCU-CAN)
- [GoWired Touch MCU](https://github.com/GoWired/GoWired-Project/wiki/main#GoWired-Touch-MCU)

### GoWired in-wall shields
In-wall shields, as the name indicates, are meant to be installed inside electrical boxes below switches. In-wall shields usually offer some kind of output (AC switches, DC dimming) and also some built-in sensors.
- [GoWired 2SSR Shield](https://github.com/GoWired/GoWired-Project/wiki/main#GoWired-2SSR-Shield)
- [GoWired RGBW Shield](https://github.com/GoWired/GoWired-Project/wiki/main#GoWired-RGBW-Shield)

### GoWired DIN rail shields
DIN rail shields are intended to handle loads in a central point of your installation, a switchboard. They usually can work with greater loads or have more channels than in-wall gear.
- [GoWired 4RelayDin Shield](https://github.com/GoWired/GoWired-Project/wiki/main#GoWired-4RelayDin-Shield)
- [GoWired 8RelayDin Shield](https://github.com/GoWired/GoWired-Project/wiki/main#GoWired-8RelayDin-Shield)

### GoWired Touch
GoWired Touch is our newest project which was developed in 2021. GoWired Touch modules combine together a touch wall switch with a wired home automation module. The architecture is analogous to our previous project, so every module consists of an MCU (this time with built-in touch sensors) and a shield. Every module can work as 1-pole or 2-pole with lighting, blinds/shutters or as a LED dimmer. This project also introduces our new approach to user experience – it will not need to be programmed by the user: all important configuration will be done by selecting options through dip switches. A possibility of reflashing the Touch MCUs will be still present though.
To work as a regular switch, GoWired Touch will utilize a fingerprint resistant, mat glass panel provided by our partner in 2 color variants: black and white. Multi-modules glass panels (up to 4) will also be available, as well as panels combining switches and sockets.
- [GoWired Touch MCU](https://github.com/GoWired/GoWired-Project/wiki/main#GoWired-Touch-MCU)
- [GoWired Touch 2Relay Shield](https://github.com/GoWired/GoWired-Project/wiki/main#GoWired-Touch-2Relay-Shield)
- [GoWired Touch RGBW Shield](https://github.com/GoWired/GoWired-Project/wiki/main#GoWired-Touch-RGBW-Shield)

### GoWired Touch Raw
As a supplement to GoWired Touch comes the ‘Raw’ series, to be used as stair switches which does not need bus communication. GoWired Touch Raw is a simple touch switch which can directly cooperate with GoWired Touch main unit.
- [GoWired Touch MCU Raw](https://github.com/GoWired/GoWired-Project/wiki/main#GoWired-Touch-MCU-Raw)
- [GoWired Touch Power DC Shield](https://github.com/GoWired/GoWired-Project/wiki/main#GoWired-Touch-DC-Power-Shield)

### GoWired Gateways
Gateways are the pieces of hardware that connects modules networks with the outside world, that is usually a home automation controllers of some kind. They should be mounted on a DIN rail in a central point of the installation. Every gateway can handle a network of several dozen modules.
- [GoWired Ethernet Gateway](https://github.com/GoWired/GoWired-Project/wiki/main#GoWired-Ethernet-Gateway)

## Software instructions
This part covers instructions about how to actually configure and upload software to GoWired modules.
- [Preparing IDE](https://github.com/GoWired/GoWired-Project/wiki/main#Preparing-IDE)
- [Using Configuration.h file](https://github.com/GoWired/GoWired-Project/wiki/main#Using-Configuration.h-file)
- [Configuring software for the Gateway](https://github.com/GoWired/GoWired-Project/wiki/main#Configuring-software-for-the-Gateway)

## Installing GoWired
This section covers materials about physical installation of GoWired modules. 
- [Preparing electrical installation](https://github.com/GoWired/GoWired-Project/wiki/main#Preparing-electrical-installation)