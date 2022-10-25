# Austrian AGT Board for TW39

<img src="https://telexforum.de/download/file.php?id=4719&t=1" width="640px">

For details of the re-engineering see [Electronic_AGT](Electronic_AGT)

### Austrian AGT

An AGT is a converter to adapt a historic teletype with current loop (TW39) to a frequency shift keying station (ED1000).

The device contains of 
- regulated power supply (+60V, -60V and +12V)
- converter electronic H-bridge (RX, TX)
- connector for a SEU-B device (ED1000 transceiver)
- ADo8 connector for teletype current loop
- power connector (Shuko) for teletype power
- ADo8 cable to station
- power cable to wall outlet
- housing

The name stands for German "Anschaltgerät"

### Inside AGT

There are 2 independent supplys on the same PCB.

The +60V and -60V part has a common ground. Over the H-bridge the supply provides the 120V for the current loop. The voltage is regulated by darlington transistors and z-diodes.

The 12V part powers the data side (TX, RX) and the SEU-B device. The voltage is regulated by a LM7812 regulator.

For powering a bigger uC (like RPi) it is recommended to use the voltage before the regulator (20V) to prevent overheating the LM7812.

> Note: The 60V and 12V parts are galvanic isolated.

> __*IMPORTANT! The 0V-power-level is connected to earth (PE). Using an oscilloscope can damage the circuit!*__

### Connectors AGT

##### Connector AGT X1

| Pin | Cable Color | Name | Comment |
| --- | --- | --- | --- |
| 1 | wt | in b | connected to X2-1
| 2 | br | in a | connected to X2-2
| 3 | ye | out b | connected to ADo8 4
| 4 | gn | out a | connected to ADo8 1
| 5 |  |  | nc
| 6 |  | 12V | 12V 
| 7 |  | GND | GND

##### Connector AGT X2

| Pin | Cable Color | SEU-B Pin | SEU-B Name | Comment |
| --- | --- | --- | --- | --- |
| 1 | wt | 3 | b | connected to X1-1
| 2 | br | 2 | a | connected to X1-2
| 3 | gn | 4 | T0 | GND
| 4 | ye | 9 | T+ | 12V
| 5 | gy | 11 | T- | GND
| 6 | rs | 12 | Dan | RX - from AGT to uC
| 7 | bl | 15 | Dab | TX - from uC to AGT
| 8 | rd | 17 | B+ | 12V 
| 9 | bk | 19 | B0 | GND

### Connectors Board

##### Connector SEU

| Pin | Cable Color | SEU Name | Comment |
| --- | --- | --- | --- |
| 3 | wt | b | connected to ADo8-cable pin 1
| 2 | br | a | connected to ADo8-cable pin 4
| 4 | gn | T0 | GND
| 9 | ye | T+ | 12V
| 11 | gy |T- | GND
| 12 | rs | Dan | AGT_RX - from AGT to uC (pullup resistor of 5.6kOhm to 12V)
| 15 | bl | Dab | AGT_TX - from uC to AGT (pullup resistor of ?kOhm to 12V)
| 17 | rd | B+ | 12V 
| 19 | bk | B0 | GND

> Note: The original SEU-card uses 21 of the 31 pins

### Processors

##### Raspberry Pi (1, 2, 3A, 3B, Zero, Zero W, Zero 2W)

| Pin | Signal | Name | Comment |
| --- | --- | --- | --- |
| 2, 4 | +5V | 5V | 
| 1, 17 | +3.3V | 3V3 | 
| 6, 9, 14, 20, 25, 30, 34, 39 | GND | GND | 
| 11 | TXD | GPIO17 | Send data
| 13 | RXD | GPIO27 | Receive data
| 15 | POL | GPIO22 | Polarity change 
| 21 | POW | GPIO9 | Power saving relay/SSR
| 19 | DIAL_SW | GPIO10 | Dial switch - connected to RXD
| 16 | LED_R | GPIO23 | Duo-LED status
| 18 | LED_G | GPIO24 | Duo-LED status
| 24 | BT1 | GPIO8 | Button 1
| 26 | BT1 | GPIO7 | Button 1
| 29 | BT1 | GPIO5 | Button 1
| 31 | BT1 | GPIO6 | Button 1
| 23 | AUX | GPIO11 | Auxiliary output
| 5 | I2C_SCL | GPIO3 | 
| 3 | I2C_SDA | GPIO2 |

##### Raspberry Pi Pico (W)

https://www.elektronik-kompendium.de/sites/raspberry-pi/2611051.htm

<img src="https://www.elektronik-kompendium.de/sites/raspberry-pi/bilder/raspberry-pi-pico-gpio.png" width="640px">

| Pin | Signal | Name | Comment |
| --- | --- | --- | --- |
| 39 | +5V | VSYS | 
| 36 | +3.3V | 3V3 | 
| 3, 8, 13, 18, 23, 28, 33, 38 | GND | GND | 
| 26 | TXD | GPIO20 | Send data
| 27 | RXD | GPIO21 | Receive data
| 29 | POL | GPIO22 | Polarity change 
| 31 | POW | GPIO26 | Power saving relay/SSR
| ? | LED_R | GPIO? | Duo-LED status
| ? | LED_G | GPIO? | Duo-LED status
| ? | BT1 | GPIO? | Button 1
| ? | BT1 | GPIO? | Button 1
| ? | BT1 | GPIO? | Button 1
| ? | BT1 | GPIO? | Button 1
| 25 | I2C_SCL | GPI19 | 
| 24 | I2C_SDA | GPI18 |

##### ESP32 DevKitC V4

https://randomnerdtutorials.com/esp32-pinout-reference-gpios/

https://www.mischianti.org/2021/07/17/esp32-devkitc-v4-high-resolution-pinout-and-specs/

<img src="https://www.mischianti.org/wp-content/uploads/2021/07/ESP32-DEV-KIT-DevKitC-v4-pinout-mischianti.png" width="640px">

| Pin | Signal | Name | Comment |
| --- | --- | --- | --- |
| 19 | +5V | 5V | 
| 1 | +3.3V | 3V3 | 
| 14, 20, 26 | GND | GND | 
| 32 | TXD | GPIO4 | Send data
| 30 | RXD | GPIO17 | Receive data
| 31 | POL | GPIO16 | Polarity change 
| ? | POW | GPIO? | Power saving relay/SSR
| ? | LED_R | GPIO? | Duo-LED status
| ? | LED_G | GPIO? | Duo-LED status
| ? | BT1 | GPIO? | Button 1
| ? | BT1 | GPIO? | Button 1
| ? | BT1 | GPIO? | Button 1
| ? | BT1 | GPIO? | Button 1
| 27 | I2C_SCL | GPI19 | 
| 28 | I2C_SDA | GPI18 |

? = any GPIO of: 4, 5, 13, 16...33, (34...39 input only, no pullup)

##### ESP32 M5Stack Atom Lite

https://docs.m5stack.com/en/core/atom_lite

<img src="https://static-cdn.m5stack.com/resource/docs/products/core/atom_lite/atom_lite_map_01.webp" width="640px">

| Pin | Signal | Name | Comment |
| --- | --- | --- | --- |
| 8 | +5V | 5V | 
| 1 | +3.3V | 3V3 | 
| 9 | GND | GND | 
| 5 | TXD | G33 | Send data
| 4 | RXD | G23 | Receive data
| 3 | POL | G19 | Polarity change 
| 2 | POW | G22 | Power saving relay/SSR
| 6 | I2C_SCL | G21 | 
| 7 | I2C_SDA | G25 |

##### CH340-Interface


| Pin | Signal | Name | Comment |
| --- | --- | --- | --- |
| 1 | GND | GND | 
| 3 | TXD | TXD | Send data
| 2 | RXD | RXD | Receive data
| 4 | POL | ? | Polarity change 
| 5 | POW | ? | Power saving relay/SSR

? = control pins DTR, CTS, RTS, 

### Additional Connectors

##### I2C

Groove-pinout with JST 2mm

| Pin | Signal | Comment |
| --- | --- | --- |
| 1 | GND | GND | 
| 2 | +5V | 5V | 
| 3 | I2C_SCL |  | 
| 4 | I2C_SDA |  |

##### Power Saving Relay/SSR

PSK or Std 2,54

| Pin | Signal | Comment |
| --- | --- | --- |
| 1 | GND | GND | 
| 2 | Relay | Switched 12V max ?mA| 

##### Buttons

PSK or Std 2,54

| Pin | Signal | Comment |
| --- | --- | --- |
| 1 | GND | GND | 
| 2 | Button 1 | Switched to GND| 
| 3 | Button 2 | Switched to GND| 
| 4 | Button 3 | Switched to GND| 
| 5 | Button 4 | Switched to GND| 

##### Status LED

Duo-LED with common cathode

PSK or Std 2,54

| Pin | Signal | Comment |
| --- | --- | --- |
| 1 | GND | GND | 
| 2 | LED_R | | 
| 3 | LED_G | | 


