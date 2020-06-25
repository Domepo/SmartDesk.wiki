# Setup up your Raspi
### Update
> `sudo apt-get update`<br>
> `sudo apt-get upgrade`

### Turn the SPI interface on
Go to the Raspberry pi config window <br>
> `sudo raspi-config` <br>
and enable the SPI interface

Edit the config.txt with `sudo nano /boot/config.txt`<br>

> `dtoverlay=mcp2515-can0,oscillator=16000000,interrupt=12`<br>
> `dtoverlay=spi-bcm2835-overlay`<br>

**IMPORTANT**<br>
If you hava a can-module with e.g 8000000hz or 8Mhz you must double the value.<br>
So if you have 32Mhz, set  the oscillator to 64Mhz -> 64000000hz<br>
_reboot_

**IMPORTANT**<br>
if you have a MCP2515 from china, you must cut the 5v trace from the MCP2515.
<img src="https://github.com/Domepo/SmartDesk/blob/master/img/RaspberryMCP2515%20close.jpeg" width="400" height="400" />
<img src="https://github.com/Domepo/SmartDesk/blob/master/img/Raspberry%20MCP2515.jpeg" width="400" height="400" />

### Install
>  `sudo apt-get install can-utils`<br>
_reboot_

### Setup the bitrate
> `sudo ip link set can0 up type can bitrate 500000`<br>

### Recive something
> `candump can0`

### Autosave
Everytime you reboot your raspberry, you are forced to configure it again.<br>

Type:<br>

`sudo nano /etc/network/interfaces`<br>

and paste following code under the existing code:

```bash
allow-hotplug can0
iface can0 can static
    bitrate 500000
```

### Thanks to saper_2
[nice boy](https://www.raspberrypi.org/forums/viewtopic.php?t=141052)
