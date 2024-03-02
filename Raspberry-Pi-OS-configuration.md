## Basics

- In order to make the PWM and 1-Wire to work ``/boot/firmware/config.txt`` needs to be stabbed.
	- Find the line ``dtoverlay=something something`` and add the following lines below:
		- ``dtoverlay=pwm,pin=12,func=4``
		- ``dtoverlay=w1-gpio,gpiopin=4``
		- Note the [pin configuration](https://github.com/visuve/SykeroLabs3/wiki/Pin-configuration) and [config.txt](https://github.com/visuve/SykeroLabs3/wiki/Raspberry-Pi-OS-configuration/_edit#full-bootfirmwareconfigtxt) below
	- See https://github.com/dotnet/iot/blob/main/Documentation/raspi-pwm.md and https://www.waveshare.com/wiki/Raspberry_Pi_Tutorial_Series:_1-Wire_DS18B20_Sensor for more details.

## Power optimization

- You can disable services which are not used by this project:
	- Bluetooth
		- ``sudo systemctl disable bluetooth.service``
	- [ModemManager](https://www.freedesktop.org/wiki/Software/ModemManager/)
		- ``sudo systemctl disable ModemManager.service``

## Full ``/boot/firmware/config.txt``

```
auto_initramfs=1
camera_auto_detect=0
display_auto_detect=0
disable_fw_kms_setup=1
disable_overscan=1
disable_splash=1
dtparam=audio=off
enable_tvout=0

arm_64bit=1
arm_freq=1500
arm_boost=0
gpu_freq=500

dtoverlay=pwm,pin=12,func=4
dtoverlay=w1-gpio,gpiopin=4
dtoverlay=disable-bt
dtparam=pwr_led_trigger=default-on
dtparam=act_led_trigger=default-on
dtparam=pwr_led_activelow=off
dtparam=act_led_activelow=off

```