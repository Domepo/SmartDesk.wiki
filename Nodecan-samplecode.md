# Code
Create a test file<br>
`sudo nano test.js`<br>

for test purpose you can paste follwing script:<br>
`var can = require('socketcan');

var channel = can.createRawChannel("can0", true);

// Log any message
channel.addListener("onMessage", function(msg) { console.log(msg.data); } );

// Reply any message

channel.start();
`
