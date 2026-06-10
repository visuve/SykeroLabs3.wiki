## Basics

- In order to make the PWM and 1-Wire to work ``/boot/firmware/config.txt`` needs to be stabbed.
	- Add the following lines to it:
		- ``dtoverlay=pwm,pin=12,func=4``
		- For Bosch BME680 ``dtoverlay=i2c-sensor,bme680,addr=0x77``
			- For Dallas DS18B20 ``dtoverlay=w1-gpio,gpiopin=4`` (Not in use in this project anymore)
		- Note the [pin configuration](https://github.com/visuve/SykeroLabs3/wiki/Pin-configuration) and [config.txt](#full-bootfirmwareconfigtxt) below
	- See https://github.com/dotnet/iot/blob/main/Documentation/raspi-pwm.md and https://www.waveshare.com/wiki/Raspberry_Pi_Tutorial_Series:_1-Wire_DS18B20_Sensor for more details.

## Access

- To allow SykeroLabs to control PWM and GPIO, create/edit ``/etc/udev/rules.d/99-sykerolabs.rules`` and add:
```text
KERNEL=="gpiochip*", SUBSYSTEM=="gpio", ACTION=="add", OWNER="root", GROUP="gpio", MODE="0660" 
KERNEL=="pwmchip*",  SUBSYSTEM=="pwm",  ACTION=="add", OWNER="root", GROUP="gpio", MODE="0660"
```
- To allow SykeroLabs to read serial you need to edit ``/boot/firmware/cmdline.txt``
  - Remove the ``console=serial0,115200`` key-value pair. It instructs the kernel to spawn an active login shell (an agetty process) on the hardware UART basically locking the /dev/serial0 file. After a reboot /dev/serial0 should belong to dialout group.

## Power optimization

- I found the Raspberry Pi 5 to consume too much power
	- With these optimizations I managed to reduce the consumption by about half a watt

1. Underclocking the Raspberry seems to yield best results
	- See [config.txt](#full-bootfirmwareconfigtxt) below
	- Note that reducing the clocks below ``arm_freq_min`` (i.e. 1500) or ``gpu_freq_min`` (i.e. 500) seems to have no effect, which is also noted in the [official documentation](https://www.raspberrypi.com/documentation/computers/config_txt.html#overclocking)
2. Disable the onboard leds
	- See [config.txt](#full-bootfirmwareconfigtxt) below
	- Note that this works somewhat poorly with the current kernel and will turn the power led just red...
3. You can disable services which are not used by this project:
	- Bluetooth
		- ``sudo systemctl disable bluetooth.service``
		- Also note the ``dtoverlay=disable-bt`` below
	- [ModemManager](https://www.freedesktop.org/wiki/Software/ModemManager/)
		- ``sudo systemctl disable ModemManager.service``
4. Manually set the power supply size
	- Run ``sudo rpi-eeprom-config --edit`` and add ``PSU_MAX_CURRENT=3000``
		- See Raspberry Pi documentation on [bootloader configuration](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#raspberry-pi-bootloader-configuration) and [PSUs](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#power-supply) for more details
	- This does not necessarily affect the power consumption if your PSU was small enough in the first place 

## Full ``/boot/firmware/config.txt``

```ini
# I do not care about monitors or audio;
# this is a headless setup

auto_initramfs=1
camera_auto_detect=0
display_auto_detect=0
disable_fw_kms_setup=1
disable_overscan=1
disable_splash=1
dtparam=audio=off
enable_tvout=0

arm_64bit=1

# Underclock

arm_boost=0
arm_freq=1500
gpu_freq=500

# Configure PWM & 1-Wire

dtoverlay=pwm,pin=12,func=4
# dtoverlay=w1-gpio,gpiopin=4
dtoverlay=i2c-sensor,bme680,addr=0x77
dtoverlay=disable-bt

# Configure ADC for TDS/EC sensors
dtoverlay=ads1115,addr=0x48
dtparam=cha_enable
dtparam=cha_datarate=0
dtparam=chb_enable
dtparam=chb_datarate=0

# Disable leds

dtparam=pwr_led_trigger=none
dtparam=act_led_trigger=none
dtparam=pwr_led_activelow=off
dtparam=act_led_activelow=off

# Limit USB current

usb_max_current_enable=0
```