## Color schema

- Note that the color schema does not follow any standard
  - It is based on the availability of different colored cables in nearby stores

+12v = Red
12v Ground = Black

+5v = Brown
5v Ground = Gray
5v Signals = Yellow

+3.3v = Blue
3.3v Ground = White
3.3v Signals = Green

## Connections (per pool)

| Input  | Output          |
|--------|-----------------|
| +3.3v  | EC probe +3.3v  |
| GND    | EC probe ground |
| To XXX | EC probe signal |
| Unused | Unused          |
| Unused | Unused          |
| Unused | Unused          |

| Input  | Output          |
|--------|-----------------|
| +3.3v  | Float sensor +  |
| GND    | Float sensor GND    |
| +12v   | Solenoid valve +12v |
| GND    | Solenoid valve GND  |
| +12v   | Pump +12v           |
| GND    | Pump GND            |


### TODO: add images of the devices & connections