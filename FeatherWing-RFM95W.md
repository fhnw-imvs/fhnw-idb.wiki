## Buy
* https://www.adafruit.com/product/3231 (EU = 900 MHz, ~20$)
* https://www.adafruit.com/product/1865 (connector, ~3$)
* https://www.adafruit.com/product/1858 (antenna, ~5$)
## Code
### Arduino
* https://learn.adafruit.com/the-things-network-for-feather/arduino-setup
* Library: Sketch > Include Library > Manage Libraries > MCCI LoRaWAN LMIC > Install
### Python
* https://github.com/fhnw-imvs/fhnw-idb/tree/master/data-transport/CircuitPython/lorawan_abp
## Pinout
* https://learn.adafruit.com/radio-featherwing/pinouts
<img title="CC BY-SA adafruit.com" width="640" src="https://cdn-learn.adafruit.com/assets/assets/000/035/100/large1024/feather_pinouts.jpg?1472066203"/>

See also [SPI control pins](https://learn.adafruit.com/radio-featherwing/pinouts#spi-control-pins-flexible-2-4), e.g.

<img title="CC BY-SA adafruit.com" src="https://farm8.staticflickr.com/7850/32426325757_7fe3647001_z.jpg"/>

Or use the [adapter PCB](https://github.com/fhnw-imvs/fhnw-iot/blob/master/08/Fritzing/rfm95w_adapter.fzz?raw=true):

<img title="CC BY-SA T. Amberg, FHNW" src="https://farm8.staticflickr.com/7881/46774523664_6589a634db_z.jpg"/>

### Mapping
RFM95W|Wing|ESP8266|M4|nRF52840
:---|:---|:---|:---|:---
NC|A|13|11|11
DIO0 =<br/>IRQ|B|15|10|10
DIO1|C|0|9|9
RST|D|16|6|6
CS|E|2|5|5
NC|F|NC|19|19

NC = Not Connected

#### Feather Huzzah ESP8266
<pre>const lmic_pinmap lmic_pins = {
    .nss = 2, // CS
    .rxtx = LMIC_UNUSED_PIN,
    .rst = 16, // RST
    .dio = {
        15, // DIO0 = IRQ 
        0,  // DIO1
        LMIC_UNUSED_PIN
    }
};</pre>

#### Feather M4 Express
<pre>const lmic_pinmap lmic_pins = {
    .nss = 5, // CS
    .rxtx = LMIC_UNUSED_PIN,
    .rst = 6, // RST
    .dio = {
        10, // DIO0 = IRQ 
        9,  // DIO1
        LMIC_UNUSED_PIN
    }
};</pre>

#### Feather nRF52840 Express
<pre>const lmic_pinmap lmic_pins = {
    .nss = 5, // CS
    .rxtx = LMIC_UNUSED_PIN,
    .rst = 6, // RST
    .dio = {
        10, // DIO0 = IRQ 
        9,  // DIO1
        LMIC_UNUSED_PIN
    }
};</pre>

## Resources
* https://blog.werktag.io/posts/adafruit-feather-m0-lora-on-ttn/
* https://learn.adafruit.com/using-lorawan-and-the-things-network-with-circuitpython?view=all#wiring-with-a-radio-featherwing-2-7
* https://learn.adafruit.com/radio-featherwing?view=all
* https://learn.adafruit.com/radio-featherwing?view=all#sma-edge-mount-connector-4-10
* https://learn.adafruit.com/radio-featherwing/wiring