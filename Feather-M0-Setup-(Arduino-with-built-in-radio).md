[**Primary board tutorial linked here**](https://learn.adafruit.com/adafruit-feather-m0-radio-with-rfm69-packet-radio/overview)

# Tasks

## 1. Setup Board & IDE
[Download/Setup Arduino IDE](https://www.arduino.cc/en/Main/Software)

Run Blink test code 
* Modulate blink freq: try to determine the maximum freq your eyes can detect
* [Wire up external LED + 1kOhm resistor to GPIO pins](https://learn.adafruit.com/adafruit-arduino-lesson-2-leds/overview)
* [Write new code to make external LED blink](https://learn.adafruit.com/adafruit-arduino-lesson-2-leds/blinking-the-led)
No need to test radio- nobody has a receiver yet
 
 
 
## 2. Setup two environmental sensors
Thermistor
* follow [Adafruit tutorial](https://learn.adafruit.com/thermistor/overview) 
* thermistors are 10kOhm & with B parameter 3950
* measure temp

DHT-11 or DHT-221
* follow [Adafruit tutorial](https://learn.adafruit.com/dht)
* measure temp and humidity
 
 
 
## 3. Setup OLED display (I2C protocol)
* follow [Adafruit tutorial](https://learn.adafruit.com/monochrome-oled-breakouts)
* display Hello World on OLED
* display sensor data on OLED
     
    