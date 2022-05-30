Most GoWired shields have built-in sensors which share some information with the user.

## Temperature sensor
Some shields are equipped with a temperature sensor which is used for safety and diagnostic purposes. By default module temperature is read in every main loop and reported to the controller every ~5 minutes. Reporting interval can be adjusted by the user in Configuration.h file.

If a reading will exceed a defined threshold, all module outputs will be turned off immediately and a message informing about this event will be sent to the controller.

### Compatible modules
2SSR Shield, RGBW Shield

## Current Sensor
Some shields are also equipped with a current sensor. By default current flowing through the module is measured in every main loop and reported every time the measured change is significant in comparison to the previous value (software decides if the change is significant on the basis of the current 'current value' and the previous 'current value'). 

Same as with the temperature sensor, if a reading will exceed a defined threshold, all module outputs will be turned off immediately and a message informing about this event will be sent to the controller.

### Compatible modules
2SSR Shield, RGBW Shield, 4RelayDin Shield (4 sensors), Touch 2Relay Shield, Touch RGBW Shield.