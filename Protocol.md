The protocoll allows to configure the controller to read different sensors and read/write GPIOs from the controller. It also defines how values get send and could be received.
For communication MQTT is used. For each message a topic and payload is needed. The payload always starts with the µC’s MAC adress, denoted as {MAC}. It must be in HEX-format with lower case letters, for example: 30:af:a4:03:18:68

# GPIOs

## Configuration

**MQTT-Topic**

{MAC}/gpio/config

**MQTT-Payload** 

Add new Configuration:
```
{
  "pins": [
    {
      "id": "6ds7n32dm7", //unique ID or name for this pin
      "pin": 12, //pin number
      "mode": "DO" // Possible values are ["DO", "DI"],
      "interval": 30 // Sending interval in s
    },
    {
      "id": "h5d37n122dm7",
      "pin": 14,
      "mode": "DI",
      "interval": 20, // Sending interval in s
    },
    ...
  ] 
}
```
Remove Configuration:
```
{"remove":true}
```

##Events

**MQTT-Topic** 

{MAC}/gpio/event

**MQTT-Payload**

Write digital output pin:
```
{
  "id": "h5d37n122dm7", //same unique ID from the configuration
  "write": true, // output vlalue, possible [true, false]
}
```

##Receive Values

**MQTT-Topic**

{MAC}/{id}

**MQTT-Payload** 

received payload of digital input
```
{
  "value": 1
}
```

# I2C

The I2C configuration is a little bit more complex, since it has to cover a lot of different usecases.

**MQTT-Topic** 

{MAC}/i2c/config

**MQTT-Payload** 

Add Sensor configuration:
```
{
  "dpoints":[
    {
      "id":"123hj123", //unique id or name for the data-point
      "bytes": [ //data-point is composed from following bytes
        { //take byte 0 from read_cmd 0
          "cmd": 0, //number of read_cmd
          "byte": 0 //byte number of read bytes
        },
        { //take byte 1 from read_cmd 1
          "cmd": 0,
          "byte": 1
        }
      ],
      "calc":"-46.85 + 175.72 * (a * 256.0 + b) / 65535.0" //calculation for sensor value
    },
     {
      "id":"123hj124", 
      "bytes": [
        {
          "cmd": 1,
          "byte": 0
        },
        {
          "cmd": 1,
          "byte": 1
        }
      ],
      "calc":"-6 + 125.0 * (a * 256.0 + b) / 65535.0"
    }
  ],
  "rd_cmds": [
    {
      "adr": "40", //i2c address in HEX-format
      "cmd": "F3", //read command in HEX-format
      "len": 1,   //length in byte of the read commmand
      "rd_len":3  //lenght in byte of the sensor-response
    },
    {
      "adr": "40", 
      "cmd": "F5", 
      "len": 1,
      "rd_len":3 
    }
  ] 
}
```

There are two main sections in this JSON-payload

”rd_cmds”:
Each entry of this array defines a read command of an i2c-sensor. In the given example for a SHT21 sensor there are two read-commands, where each reads 3 bytes from the sensor.

“dpoints”:
Each entry of the data-point array defines a value, which gets sent to the tangle (or cloud). The sensor value can be composed from bytes of different read commands. Therefore the “byte”-sections describes all needed bytes for the sensor-value calculation. 
The formula “calc” gives the calculation rule on how to compose the bytes to get the sensor value. The defied entries in “bytes” are numbered with a, b, c, … and can be used in the formula.

##Receive Values

**MQTT-Topic** 

{MAC}/{id}

**MQTT-Payload** 

received payload of digital input
```
{
  "value": 32.45
}
```