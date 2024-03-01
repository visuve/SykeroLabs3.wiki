## Basics

- In order to make the PWM and 1-Wire to work ``/boot/firmware/config.txt`` needs to be stabbed.
	- Find the line ``dtoverlay=something something`` and add the following lines below:
		- ``dtoverlay=pwm,pin=12,func=4``
		- ``dtoverlay=w1-gpio,gpiopin=4``
		- Note the diagram above...
	- See https://github.com/dotnet/iot/blob/main/Documentation/raspi-pwm.md and https://www.waveshare.com/wiki/Raspberry_Pi_Tutorial_Series:_1-Wire_DS18B20_Sensor for more details.

## Power optimization

- TODO: config.txt...
- You can disable services which are not used by this project:
	- Bluetooth
		- ``sudo systemctl disable bluetooth.service``
	- [ModemManager](https://www.freedesktop.org/wiki/Software/ModemManager/)
		- ``sudo systemctl disable ModemManager.service``