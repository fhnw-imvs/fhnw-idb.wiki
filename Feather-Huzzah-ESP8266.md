## Buy
* https://www.adafruit.com/product/3213 (w/ stacking headers, ~20$)

## Code
### Arduino
#### Setup (step-by-step)
* https://learn.adafruit.com/adafruit-feather-huzzah-esp8266/using-arduino-ide

#### Setup (for experts)
* USB Driver for macOS, Windows: http://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers
* On macOS, after install, go to System Preferences > Security & Privacy > General > Allow ...
* On macOS 10.12.6 Sierra or higher, if above does not work, try this USB driver legacy version: http://community.silabs.com/t5/Interface-Knowledge-Base/Legacy-OS-Software-and-Driver-Packages/ta-p/182585
* Preferences > Additional Boards Manager URL: ```http://arduino.esp8266.com/stable/package_esp8266com_index.json```
* Tools > Board > Boards Manager... > esp8266 by ESP8266 Community > (v2.4.2) > Install
* Tools > Board > Adafruit Feather HUZZAH ESP8266
* Tools > Board > Flash Size > 4M (3M SPIFFS)
* Tools > Board > CPU frequency > 80 MHz
* Tools > Board > Upload Speed > 115200
* Tools > Port > ...

#### Language
* https://www.arduino.cc/reference/en/

#### Troubleshooting
* If _Tools > Port_ is disabled, consider replacing the USB cable

## Pinout
> Note: the Particle [Grove adapter](https://github.com/tamberg/fhnw-iot/wiki/Grove-Adapters#grove-shield-for-feather) needs [this fix](https://github.com/tamberg/fhnw-iot/issues/1#issuecomment-512249694) and [this fix](https://github.com/tamberg/fhnw-iot/issues/10#issuecomment-536189495) to work with the ESP8266.

* https://learn.adafruit.com/adafruit-feather-huzzah-esp8266/pinouts/ ([.pdf](https://cdn-learn.adafruit.com/assets/assets/000/046/211/original/Huzzah_ESP8266_Pinout_v1.2.pdf?1504807178))
<img title="CC BY-SA adafruit.com" src="https://cdn-learn.adafruit.com/assets/assets/000/046/249/large1024/adafruit_products_Huzzah_ESP8266_Pinout_v1.2-1.png?1504885873"/>

## Resources
* https://www.esp8266.com/
* https://learn.adafruit.com/adafruit-feather-huzzah-esp8266
* https://learn.adafruit.com/adafruit-feather-huzzah-esp8266/faq
* https://www.youtube.com/channel/UCu7_D0o48KbfhpEohoP7YSQ by [@spiessa](https://twitter.com/spiessa)
* https://learn.adafruit.com/adafruit-feather/feather-specification
* https://github.com/adafruit/Adafruit-Feather-ESP8266-HUZZAH-PCB (PCB design files)
* https://github.com/adafruit/Fritzing-Library/ (for documentation of breadboard projects)