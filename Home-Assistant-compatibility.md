GoWired Project uses Home Assistant (besides MYSController) as a reference controller. This means that new GoWired software is always tested to work with Home Assistant.

## Home Assistant integration
To integrate GoWired installation with Home Assistant go to integrations menu and add MySensors integration. Currently available integration options are TCP and MQTT. 

### TCP configuration

Field | Example Value | Description 
--------------------|---------------------|-------------
MySensors Version | 2.3 | Version of MySensors used by your Ethernet Gateway software
Configuration file | *.json | Give it a name or leave empty to have the name generated automatically
IP Address | 192.168.1.10 | IP address of your Ethernet Gateway
Port | 5003 | Port used by your Ethernet Gateway, default 5003

### MQTT configuration
Field | Example Value | Description 
--------------------|---------------------|-------------
MySensors Version | 2.3 | Version of MySensors used by your Ethernet Gateway software
Configuration file | *.json | Give it a name or leave empty to have the name generated automatically
Retain flag | Checked | By default the retain flag is checked
topic_in_prefix| gwo | Output topic of your MQTT Gateway (default 'gwo')
topic_out_prefix | gwi | Input topic of your MQTT Gateway (default 'gwi')


All details and advanced integration options are described in [Home Assistant documentation](https://www.home-assistant.io/integrations/mysensors).