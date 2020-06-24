# Setup up your Raspi
### Update
`sudo apt-get update`<br>
`sudo apt-get upgrade`

### Turn the SPI interface on
Go to the Raspberry pi config window <br>
`sudo raspi-config` <br>
and enable the SPI interface

Edit the config.txt with `sudo nano /boot/config.txt`<br>

`dtoverlay=mcp2515-can0,oscillator=8000000,interrupt=12`<br>
`dtoverlay=spi-bcm2835-overlay`<br>


**IMPORTANT**<br>
if you have a MCP2515 from china, you must cut the 5v trace from the MCP2515.
![MCP2515 Raspberry pi 5v cut](https://github.com/Domepo/SmartDesk/blob/master/img/RaspberryMCP2515%20close.jpeg = 250x250)
<img src="https://github.com/Domepo/SmartDesk/blob/master/img/RaspberryMCP2515%20close.jpeg" width="200" height="400" />