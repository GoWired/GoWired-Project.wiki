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
Selecting inputs; 0-4 can be defined.
- `INPUT_1` - input assigned by default to pin D4
- `INPUT_2` - input assigned by default to pin A3; cannot be defined without INPUT_1
- `INPUT_3` - input assigned by default to pin A1; cannot be defined without INPUT_2
- `INPUT_4` - input assigned by default to pin A2; cannot be defined without INPUT_3

### Onboard sensors
- `POWER_SENSOR` - ACS712 analog current sensor; present on most GetWired Shields (2SSR, RGBW, 4RelayDin)
- `INTERNAL_TEMP` - MCP9000 analog temperature sensor; present on 2SSR and RGBW shields; comment it out when using 4RelayDin Shield

### External sensors
- `EXTERNAL_TEMP` - external temperature/humidity sensor (DHT22 or SHT30)

## MCU Pin Definitions
In this section it is possible to make changes to default MCU pin configuration, but it is not recommended.

## Various Definitions
### General
Usually there is no need to change these values.
- `RELAY_ON` - defines what value to use when turning relays on (default *HIGH*)
- `RELAY_OFF` - defines what value to use when turning relays off (default *LOW*)

### Internal temperature sensor
Usually there is no need to change these values.
- `MVPERC` - mV per degree celcius (default 10)
- `ZEROVOLTAGE` - voltage output of temperature sensor for 0C in mV (default 500)
- `MAX_TEMPERATURE` - maximum temperature the module can achieve before turning off the outputs and reporting error (default 85)

### Power Sensor
Change these values according to the shield being used.
- `MAX_CURRENT` - maximum current (A) the module can handle before turning off the outputs and reporting error (defaults: 2SSR - 3, RGBW - 10, 4RelayDin - 16)
- `POWER_MEASURING_TIME` - period of time (ms) during which the power sensor measures current (deafult 20)
- `MVPERAMP` - mV per 1A (defaults: 2SSR - 185, RGBW - 100, 4RelayDin - 73.3)
- `RECEIVER_VOLTAGE` - voltage (V) of the receiver for power usage calculations
- `COFSI` - value of cos(fi) for a given load: resistive load - 1, LED - 0.4-0.99

### Dimmer
- `DIMMING_STEP` - size of dimming step; increase for faster, less smooth dimming (default 1)
- `DIMMING_INTERVAL` - duration of dimming interval, increase for slower dimming (default 10)
- `DIMMING_TOGGLE_STEP` - Value to increase dimming percentage when using wall switch (default 20)

### Roller Shutter
- `RS_AUTO_CALIBRATION` - enables autocalibration of roller shutter after the first launch; before powering up the module for the first time, make sure that the roller shutter is also connected to mains; after powering up the module roller shutter should go upwards; after the calibration is finished it should be open
- `PS_OFFSET` - power sensor offset (A); values smaller than this value will be considered as 0 A (default 0.2)
- `CALIBRATION_SAMPLES` - number of calibration samples for roller shutter calibration (default 2)
- `UP_TIME` - upwards movement duration; works only when autocalibration is disabled
- `DOWN_TIME` - downwards movement duration; works only when autocalibration is disabled

### Heating system section thermometer
- `HEATING_SECTION_SENSOR` - every module on the same RS485 bus can report temperature values directly to a GetWired Heating Controller; define this to enable this feature
- `MY_HEATING_CONTROLLER` - if `HEATING_SECTION_SENSOR` is defined, specify the Node ID number of the GetWired Heating Controller

### Other
- `INTERVAL` - interval value (ms) for reporting readings of some sensors (right now onboard and external temperature sensors, default 300000)
- `INIT_DELAY` - value (ms) used to calculate a wait time during the initialization process (default 200)
- `LOOP_TIME` - main loop wait time (default 100)

## Output config
In this section it is possible to configure some advanced options regarding outputs.

### DOUBLE_RELAY
- `RELAY_ID_1` - child ID of the first relay in 2SSR Shield (default 0)
- `RELAY_ID_2` - child ID of the second relay in 2SSR Shield (default 1)
- `RELAY_1` - pin of the first relay in 2SSR Shield (default *OUTPUT_PIN_1*)
- `RELAY_2` - pin of the second relay in 2SSR Shield (default *OUTPUT_PIN_2*)
- `BUTTON_1` - pin of the first button in 2SSR Shield (default *INPUT_PIN_1*)
- `BUTTON_2` - pin of the second button in 2SSR Shield (default *INPUT_PIN_2*)
- `NUMBER_OF_RELAYS` - do not modify













