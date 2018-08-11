Code in this repo is a server, aka slave. It will be running on Arduino.
When one wants to create client, aka master. That is when you need a process which will be requesting data reads or data writes, for example on your PC using USB-to-RS485 transmitter, here is example of client code using libmodbus - a standard library available on linunx.
https://github.com/lucasso/WaterServer