To build a global database of boards and sensors we need help from the community. But the community needs help too, because providing a digital twin of a board or sensor is quite complex. We wanna build the most intuitive tool for creating, testing and deploying hardware templates.

Up to start we support 2 types of devices:

**Boards:** Microcontollerboards like ESP32, ESP8266 and many more. Those masterdevice can be flashed with our firmware and configured remotely afterwards

**Sensors:** Those can be anything. Buttons, Relais or even whole I2C sensors. 

Basically we break those devices down to the basics: Pins with specific functions can do something. Our firmware knows those specialities and can read a configuration in form of a JSON object. Through this object we can configure every pin of the microcontroller.

We want to invite every developer out there to join us building the first open database of devices!

Do you want to help students, web developer, and a lot of other interested people joining the embedded army? [Write us a mail](mailto:office@autonoma.cloud), we would be very happy to hear about your thoughts :) 

Here you can see what our editor looks like. It's no rocket science to create new templates with our wizard:
![](https://app.autonoma.cloud/github/boardpins.png)