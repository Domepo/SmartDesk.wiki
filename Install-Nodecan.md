# Install Nodejs
Update the raspi<br>
> `sudo apt-get update && sudo apt-get update `<br>

Download the latest version of Nodejs<br>

> `curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -` <br>

Install
> `sudo apt-get install -y nodejs`<br>

Test if nodejs work
> `node -v`<br>

[Detailed installation](https://www.w3schools.com/nodejs/nodejs_raspberrypi.asp)
# Install npm
for nodecan you will need the package installer npm.<br>
> `sudo apt-get install npm`

# Install Nodecan
Install socketcan / nodecan
> `npm install socketcan`<br>
https://github.com/sebi2k1/node-can
