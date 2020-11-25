**What you need**
* ESP32
* Relais, I2C Sensors, LEDs of your choice

**Install esp-idf**

Follow the official documentation of espressif
https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html

You will need the version 4.2.

`git clone -b release/v4.2 --recursive https://github.com/espressif/esp-idf.git`

**Get the base firmware**

Download this repository and enter the folder

```
git clone https://github.com/autonoma-official/Connectr
cd Connectr
```
**Configuration**

The only thing you have to change is in the file Connectr/main/config.h
Enter a client id and IP for the MQTT broker where the Streams-mqtt-gateway is connectd.
Done. All the other stuff is done automatically or during the first launch.

Now, you can flash the firmware to you ESP32. Enter the main directory "Connectr/" and run:
```
idf.py -p PORT [-b BAUD] flash
```

**Set up the Streams-mqtt-gateway**

Use the great instruction from IoT2Tangle

https://github.com/iot2tangle/Streams-mqtt-gateway


