## Setup RPi Zero
1. [Solder headers](https://www.youtube.com/watch?v=8Z-2wPWGnqE)
2. Load Raspberry Pi OS (32-bit) Lite onto SD card
3. Attach peripherals using adapters (usb keyboard, hdmi)
4. Power on, configure for US (keyboard, language, wifi etc), log in (default user: pi, pswd: raspberry)
5. Setup wifi through commmand line (sudo raspi-config)
6. Update packages (sudo apt-get update, sudo apt-get upgrade)
7. Review basic bash terminal commands (ls, cd, chmod, man, ~, .., grep, sudo, history)

## Setup Radio Bonnet module
1. Follow [Adafruit tutorial](https://learn.adafruit.com/adafruit-radio-bonnets/overview)
2. Get OLED working
* display Hello World!
* display RPi IP address

## Setup DHT-22 sensor
1. Solder 3 header pins to 3V, GND, and GPIO #4 pins on bonnet
2. Follow [tutorial](https://learn.adafruit.com/dht-humidity-sensing-on-raspberry-pi-with-gdocs-logging)
