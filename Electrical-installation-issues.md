## Decentralized architecture
GetWired recommends decentralized architecture, that is, installing GetWired modules in-wall all around a building. In this case only one additional cable is needed to be installed in addition to the traditional electrical infrastructure - no need of star topology in case of 230 (110) VAC cables.

## RS485 Bus

### Bus cable
Though a standard twisted pair cat. 5e wire is capable of serving as GetWired Bus, we recommend using EIB/KNX data transmission **2x2x0.8 mm^2** wire. 

### Bus requirements

When using GetWired default baud rate of 57 600 bps, the bus can technically be as long as 1200 m. In practice though, this value is difficult to achieve since the existence of **voltage drop**. Though the voltage drop is not as high as it could be expected (thanks to the energy efficiency of GetWired modules), it is recommended to use various techniques to reduce it. This includes:
- planning one bus for every floor of the building to keep the buses short enough,
- installing both ends of the bus wire in the electrical switchboard, so it could be supplied from both sides,

There are also some build-in limitations in GetWired hardware:
- maximum number of modules on one bus - 63,
- maximum current (fused on Gateway) - 3 A.

Also, GetWired modules are 'voltage drop ready' and can work under 7-14 VDC.

### Installing bus cable
Bus cable in a decentralized installation has to be dragged from the electrical switchboard (central point of the system) through all electrical boxes. It is recommended to install both ends of bus wire in the switchboard. It is also important to keep a proper distance between signal wires (bus) and power wires (110/230 VAC), especially on long distances. It is recommended to use separate installation zones for the 2 kinds of wires.

## Other electrical issues

### Electrical equipment
GetWired does not require any kind off special electrical equipment, but the best choice is to use normally open switches (bell switches).

### Recommended bus power source
GetWired should be able to be used with various power sources capable of supplying 12 VDC, 3A with no issues. Our recommendation though is Mean Well HDR series, with HDR-30-12 for smaller installations and HDR-60-12 for larger ones.
