# Button
<img title="(c) seeedstudio.com" width="150" src="https://c2.staticflickr.com/8/7922/47017455362_0ae8aa600e_m.jpg"/>

## Buy
* https://www.seeedstudio.com/Grove-Button-p-766.html (~2$)
## Pinout
Connect to Grove D&lt;XY&gt;

Color|Signal
:---|:---
Black|GND
Red|VCC (3.3V)
White|NC
Yellow|SIG (Digital)

## Code
### Arduino
* https://www.arduino.cc/reference/en/language/functions/digital-io/digitalread/ (built-in)
* Example: File > Examples > Basics > DigitalReadSerial
* Example: File > Examples > Digital > Button
### Java on Raspberry Pi
* TODO
### Node.js on Raspberry Pi
* TODO
### Python on Raspberry Pi
* Library: https://github.com/Seeed-Studio/grove.py

## Resources
* http://wiki.seeedstudio.com/Grove-Button/

# Light Sensor v1.2
<img title="(c) seeedstudio.com" width="150" src="https://c2.staticflickr.com/8/7904/47017455272_85d562ebc7_m.jpg"/>

## Buy
* https://www.seeedstudio.com/Grove-Light-Sensor-v1-2-p-2727.html (~3$)

## Pinout
Connect to Grove A&lt;XY&gt;

Color|Signal
:---|:---
Black|GND
Red|VCC (3.3V)
White|NC
Yellow|SIG (Analog)

## Code
### Arduino
* https://www.arduino.cc/reference/en/language/functions/analog-io/analogread/ (built-in)
* Example: File > Examples > AnalogReadSerial
### Python on Raspberry Pi
* Library: https://github.com/Seeed-Studio/grove.py
## Resources
* http://wiki.seeedstudio.com/Grove-Light_Sensor/

# Rotary Angle Sensor
<img title="(c) seeedstudio.com" width="150" src="https://c2.staticflickr.com/8/7914/47069477541_e490cb831e_m.jpg"/>

## Buy
* https://www.seeedstudio.com/Grove-Rotary-Angle-Sensor-p-770.html (~3$)
## Pinout
Connect to Grove A&lt;XY&gt;

Color|Signal
:---|:---
Black|GND
Red|VCC (3.3V)
White|NC
Yellow|SIG (Analog)

## Code
### Arduino
* https://www.arduino.cc/reference/en/language/functions/analog-io/analogread/ (built-in)
* Example: File > Examples > AnalogReadSerial
### Python on Raspberry Pi
* Library: https://github.com/Seeed-Studio/grove.py
## Resources
* http://wiki.seeedstudio.com/Grove-Rotary_Angle_Sensor/

# Temperature & Humidity Sensor (DHT11)
<img title="(c) seeedstudio.com" width="300" src="https://c2.staticflickr.com/8/7895/32128011907_1fb438460d.jpg"/>

## Buy
* https://www.seeedstudio.com/Grove-Temperature-Humidity-Sensor-DHT1-p-745.html (~6$)
## Pinout
Connect to Grove D&lt;XY&gt;

Color|Signal
:---|:---
Black|GND
Red|VCC (3.3V)
White|NC
Yellow|SIG (Digital)

## Code
### Arduino
#### ESP8266
* Library: Sketch > Include Library > Manage Libraries... > **DHTesp** > Install 
* Example: File > Examples > DHT sensor library for ESPx > DHT_ESP8266
    * In the example code, make sure to use DHT11<pre>
//dht.setup(..., DHTesp::DHT22);
dht.setup(..., DHTesp::DHT11);</pre>

#### nRF52840
* Library: Sketch > Include Library > Manage Libraries... > **Grove DHT11** > Install 
* Example: File > Examples > Grove Temperature and Humidity Sensor > DHTtester
    * In the example code, make sure to use DHT11<pre>
//#define DHTTYPE DHT22
#define DHTTYPE DHT11</pre>

### Python on Raspberry Pi
* Library: https://github.com/Seeed-Studio/grove.py
## Resources
* http://wiki.seeedstudio.com/Grove-TemperatureAndHumidity_Sensor/
* https://github.com/Seeed-Studio/Grove_Temperature_And_Humidity_Sensor

# Ultrasonic Ranger
<img title="(c) seeedstudio.com" width="300" src="https://c2.staticflickr.com/8/7920/47069566171_55329078d0.jpg"/>

## Buy
* https://www.seeedstudio.com/Grove-Ultrasonic-Ranger-p-960.html (~4$)
## Pinout
Connect to Grove D&lt;XY&gt;

Color|Signal
:---|:---
Black|GND
Red|VCC (3.3V)
White|NC
Yellow|SIG (Digital, PWM)

## Code
### Arduino
* Library: Sketch > Include Library > Manage Libraries... > Grove Ultrasonic Ranger > Install
* Example: File > Examples > Grove Ultrasonic Ranger > UltrasonicDisplayOnTerm
### Python on Raspberry Pi
* Library: https://github.com/Seeed-Studio/grove.py
## Resources
* http://wiki.seeedstudio.com/Grove-Ultrasonic_Ranger/
* https://github.com/Seeed-Studio/Grove_Ultrasonic_Ranger/ ([.zip](https://github.com/Seeed-Studio/Grove_Ultrasonic_Ranger/archive/master.zip))
