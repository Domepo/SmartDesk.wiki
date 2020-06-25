# Code
Create a test file<br>

> `sudo nano test.js`<br>
or<br>
> `sudo touch test.js`<br>

for test purpose you can paste follwing script:<br>

```javascript 
var can = require('socketcan');
//our canbus is the can0
var channel = can.createRawChannel("can0", true);

// Log all data [8bit]
channel.addListener("onMessage", function(msg) { console.log(msg.data); } );

// Log everything | uncomment this and comment the code above
//channel.addListener("onMessage", function(msg) { console.log(msg); } );

channel.start();
```
