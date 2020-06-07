# Grove Shield for Feather
## Buy
* https://www.seeedstudio.com/Grove-Shield-for-Particle-Mesh-p-4080.html (~3$)
* https://www.seeedstudio.com/Grove-Starter-Kit-for-Particle-Mesh-p-3038.html (Kit ~29$)
* https://store.particle.io/products/grove-starter-kit?variant=13981942612037 (Kit ~35$)
## Code
### Arduino
* See [sensors](./Grove-Sensors) & [actuators](./Grove-Actuators)
## Pinout
> Note: to make the ESP8266 work with this adapter, use [this fix](https://github.com/tamberg/fhnw-iot/issues/1#issuecomment-512249694) and [this fix](https://github.com/tamberg/fhnw-iot/issues/10#issuecomment-536189495).

<img title="CC BY-SA tamberg.org" src="https://c1.staticflickr.com/5/4809/46259628264_2bba60a797_b.jpg"/>

* [Layout](https://community.particle.io/uploads/default/original/3X/f/5/f53141349fdb736887dbd6e5bc55586220be32ba.png) via [this forum post](https://community.particle.io/t/particle-mesh-starter-kit-grove-adapter-issue/48059/2) or [as a ZIP](https://github.com/SeeedDocument/Grove-Shield-for-Particle-Mesh/raw/master/res/Grove%20Shield%20for%20Particle%20Mesh.zip) from Seeed.

### Mapping
Grove|ESP8266|M4|nRF52840
:---|:---|:---|:---
A0 |A0 (ADC)|A0|A0
A1 |**NC**<sup>*</sup> |A1|A1
A2 |**NC**|A2|A2
A3 |**NC**|A3|A3
A4 |**NC**|A4|A4
A5 |**NC**|A5|A5
D2 |2  |**5**|**5**
D3 |**16**|**6**|**6**
D4 |**0**|**9**|**9**
D5 |**15**|**10**|**10**
D6<sup>**</sup>|**5**|**21**|**21**
D7<sup>**</sup>|**4**|**22**|**22**
I2C_1 SCL|**5** (SCL)|**21** (SCL)|**21** (SCL)
I2C_1 SDA|**4** (SDA)|**22** (SDA)|**22** (SDA)
I2C_2 SCL|**5** (SCL)|**21** (SCL)|**21** (SCL)
I2C_2 SDA|**4** (SDA)|**22** (SDA)|**22** (SDA)
UART TX|TX  |**1** (TX) |**1** (TX)
UART RX|RX  |**0** (RX) |**0** (RX)

<sup>*</sup>) NC = Not Connected

<sup>**</sup>) Only if I2C not used

## Resources
* https://docs.particle.io/datasheets/accessories/mesh-accessories/#grove-shield

# Grove Base Hat for Raspberry Pi
## Buy
* https://www.seeedstudio.com/Grove-Base-Hat-for-Raspberry-Pi-Zero-p-3187.html (~9$)

## Code
### Python on Raspberry Pi
* Library: https://github.com/Seeed-Studio/grove.py

## Pinout
<img title="Image (c) seeedstudio.com" src="https://c2.staticflickr.com/8/7908/46322891174_d7aede24dc_o.jpg"/>

### Mapping

Grove|Raspberry Pi
:---|:---
A0 |*
A1 |*
A2 |*
A3 |*
A4 |*
A5 |*
D5 |GPIO/BCM pin 5
D6 |GPIO/BCM pin 6
D16 |GPIO/BCM pin 16
D17 |GPIO/BCM pin 17
PWM 12 |GPIO/BCM pin 12 (PWM0)
PWM 13 |GPIO/BCM pin 13 (PWM1)
I2C SDA |SDA
I2C SCL |SCL
UART TX |TX
UART RX |RX

*) available via I2C

## Resources
* http://wiki.seeedstudio.com/Grove_Base_Hat_for_Raspberry_Pi_Zero/

# Grove Jumper Wires
<img src="https://c2.staticflickr.com/8/7813/40261306743_f738253c36_z.jpg"/>

## Buy
* https://www.seeedstudio.com/Grove-4-pin-Female-Jumper-to-Grove-4-pin-Conversion-Cable-5-PCs-per-PAc-p-1020.html (~4$)
* https://www.seeedstudio.com/Grove-4-pin-Male-Jumper-to-Grove-4-pin-Conversion-Cable-5-PCs-per-Pac-p-1565.html (~3$)

## Pinout
Color|Signal
:---|:---
Black|GND
Red|3.3V
White|Data*
Yellow|Data*

*) Digital, analog or protocol specific signal, depending on the Grove or breakout module.

## Use
* Connect breadboard modules to a microcontroller via Grove adapter
* Connect Grove modules to a microcontroller without Grove adapter hardware
* Connect Grove modules to a Grove Shield for Feather with no free Grove ports remaining