## General remarks
Configuration.h is meant to keep all the definitions in one place and therefore make the configuration process easier and faster. There are some more important definitions (which usually has to be defined) - they will be highlighted with **bold**.

## Identification
- **`MY_NODE_ID`** (Node ID) – a unique number, extremely important to define, range 1-255 (every module on the same RS485 bus must have an unique Node ID number)
- `SN` (Sketch Name) - keep it short and distinctive
- `SV` (Sketch Version) - has no effect.

## Transmission settings
- **`MY_RS485`** - enables RS485 transport layer
- **`MY_RS485_DE_PIN`** - defines an ATmega pin responsible for enabling the RS485 transceiver (default 7)
- **`MY_RS485_BAUD_RATE`** - sets RS485 transmission baud rate (default 57600)
- **`MY_RS485_HWSERIAL`** - enables hardware serial (default *Serial*)
- `MY_RS485_SOH_COUNT` - helps avoiding collisions (default 3)
- `MY_OTA_FIRMWARE_FEATURE` - enables firmware-over-the-wire updates (defined by default)
- `MY_TRANSPORT_WAIT_READY_MS` - defines a period of time to wait for gateway to respond at startup (default 60000)

## Quick config
### Output config
Selecting output mode; only one mode can be defined at a time.
- `DOUBLE_RELAY` - use with 2SSR Shield; 2 independent relays controlled from buttons connected between D2, D3 and GND pins
- `ROLLER_SHUTTER` - use with 2SSR Shield; roller shutter controller with autocalibration (see below); dedicated buttons D2, D3
- `FOUR_RELAY` - use with 4RelayDin Shield; 4 independent relays with power consumption calculation for every channel; to use it disable `INTERNAL_TEMP`
- `DIMMER` - use with RGBW Shield; 1-channel LED dimmer (use with one colour LED tapes); dedicated buttons D2, D3
- `RGB` - use with RGBW Shield; 3-channel LED dimmer (use with RGB LED tapes); dedicated buttons D2, D3
- `RGBW` - use with RGBW Shield; 4-channel LED dimmer (use with RGBW LED tapes); dedicated buttons D2, D3

### Input config






