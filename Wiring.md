## Color schema

- Note that the color schema does not follow any standard
  - It is based on the availability of different colored cables in nearby stores


| Current      | Color  |
|--------------|--------|
| +12v         | Red    |
| 12v GND      | Black  |
| +5v          | Brown  |
| 5v GND       | Gray   |
| 5v Signals   | Yellow |
| +3.3v        | Blue   |
| 3.3v GND     | White  |
| 3.3v Signals | Green  |

## Connections (per pool)

| Input              | Output          |
|--------------------|-----------------|
| RPi ADC AIN X      | EC probe signal |
| RPi ADC Hat +3.3v  | EC probe +3.3v  |
| RPi ADC GND        | EC probe ground |
| Unused             | Unused          |
| Unused             | Unused          |
| Unused             | Unused          |

| Input                           | Output              |
|---------------------------------|---------------------|
| RPi Relay Board +5v             | Float sensor +5v    |
| RPi Relay Board Channel X Input | Float sensor GND    |
| RPi Relay Board Channel X A     | Solenoid valve +12v |
| Solar Panel Controller Load GND | Solenoid valve GND  |
| RPi Relay Board Channel Y A     | Pump +12v           |
| Solar Panel Controller Load GND | Pump GND            |


### TODO: add images of the connections