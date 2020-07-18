## Buy
* https://www.adafruit.com/product/4062 (~25$)
## Code
### Arduino
#### Setup (step-by-step)
* https://learn.adafruit.com/adafruit-arduino-ide-setup/windows-driver-installation
* https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/arduino-bsp-setup
#### Setup (for experts)
* https://github.com/adafruit/Adafruit_Windows_Drivers/releases/latest
* Preferences > Additional Boards Manager URL: ```https://www.adafruit.com/package_adafruit_index.json```
* Tools > Board > Boards Manager... > Adafruit nRF52
* Linux only:
    <pre>$ sudo apt-get install python3
  $ pip3 install --user adafruit-nrfutil
  $ adafruit-nrfutil version
  adafruit-nrfutil version 0.5.3.post12</pre>
  If the modem manager interferes with adafruit-nrfutil, try
  <pre>$ sudo bash -c "systemctl stop ModemManager&&systemctl disable ModemManager"</pre>
* Tools > Board > Adafruit Bluefruit nRF52840 Feather Express
* Tools > Port > ...

#### Libraries
* Library: https://github.com/adafruit/Adafruit_nRF52_Arduino ([.zip](https://github.com/adafruit/Adafruit_nRF52_Arduino/releases/latest))
* Example: File > Examples > Adafruit BLE Libraries for Bluefruit52 > ...

#### Troubleshooting
* If you get _Error loading Python lib_ on older versions of MacOS, build _adafruit-nrfutil_ from source: https://github.com/adafruit/Adafruit_nRF52_Arduino/issues/184#issuecomment-423879874
* If the nRF52840 USB does not show up in _Tools > Port_ anymore, try to update the bootloader:
https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/update-bootloader
    * Double-click the nRF52840 reset button to mount ```/Volumes/NRF52BOOT```
    * Download the latest DFU firmware, e.g. [feather_nrf52840_express_bootloader-0.2.9_s140_6.1.1.zip](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases/download/0.2.9/feather_nrf52840_express_bootloader-0.2.9_s140_6.1.1.zip)
    * On MacOS, using [adafruit-nrfutil-macos](https://github.com/adafruit/Adafruit_nRF52_nrfutil/releases/download/%24%28APPVEYOR_REPO_TAG_NAME%29/adafruit-nrfutil-macos), type<pre>
$ ls /dev/cu.*
$ ./adafruit-nrfutil-macos --verbose dfu serial --package feather_nrf52840_express_bootloader-0.2.9_s140_6.1.1.zip -p /dev/cu.usbmodem<ABCD> -b 115200 --singlebank --touch 1200</pre>
    * On Windows, using [adafruit-nrfutil.exe](https://github.com/adafruit/Adafruit_nRF52_nrfutil/releases/latest), type<pre>
$ adafruit-nrfutil.exe --verbose dfu serial --package feather_nrf52840_express_bootloader-0.2.9_s140_6.1.1.zip --port COM<XY> -b 115200 --singlebank --touch 1200</pre>

#### Language
* https://www.arduino.cc/reference/en/

### CircuitPython
#### Setup
* https://circuitpython.org/board/feather_nrf52840_express/

#### Language & API
* https://www.python.org/doc/
* http://docs.micropython.org/en/latest/

## Pinout
* https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/pinouts
* <s>https://learn.adafruit.com/bluefruit-nrf52-feather-learning-guide/device-pinout</s> (see [#15](https://github.com/tamberg/fhnw-iot/issues/15))
<img title="CC BY-SA adafruit.com" src="https://cdn-learn.adafruit.com/assets/assets/000/068/578/large1024/circuitpython_Screenshot_2019-01-02_at_12.04.27.png?1546446487"/>

## Resources
* https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather ([.pdf](https://cdn-learn.adafruit.com/downloads/pdf/introducing-the-adafruit-nrf52840-feather.pdf))
* https://www.nordicsemi.com/Products/Low-power-short-range-wireless/nRF52840
* https://www.bluetooth.com/specifications/%20bluetooth-core-specification/bluetooth5
* https://www.arm.com/products/silicon-ip-cpu/cortex-m/cortex-m4
* https://learn.adafruit.com/adafruit-feather/feather-specification
* https://github.com/adafruit/Adafruit-nRF52-Bluefruit-Feather-PCB (PCB design files)
* https://github.com/adafruit/Fritzing-Library/ (for documentation of breadboard projects)