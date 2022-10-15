# Austrian AGT Hack for TW39

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/cd/AGT1.JPG/1280px-AGT1.JPG" width="640px">
Source: Wikipedia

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

### The Hack

The AGT is available for low money but it is not delivered with the SEU-B device.

The idea was to use:
- the power supply with +60V and -60V (=120V) for the current loop
- the 12V for powering the micro-controller (uC) - or better the 20V before the linear regulator (additional cable needed)
- the H-bridge for pulsing and switching polarity of the current loop
- the ADo8 connector to plugin the teletype with original (historical) connectors
- the power connector (Shuko) and a SSR to switch power of the teletype (optional)

To adapt a uC (e.g. ESP32, RPi) to the AGT only 2 transistors, a z-diode and 3 resistors are needed.

> TODO: schematics are following...

> Note: TXD and/or RXD have to be inverted in software or in voltage converter (transistors)

> __*Status: tested and working*__

### Power Supply

There are 2 independent supplys on the same PCB.

The +60V and -60V part has a common ground. Over the H-bridge the supply provides the 120V for the current loop. The voltage is regulated by darlington transistors and z-diodes.

The 12V part powers the data side (TX, RX) and the SEU-B device. The voltage is regulated by a LM7812 regulator.

For powering a bigger uC (like RPi) it is recommended to use the voltage before the regulator (20V) to prevent overheating the LM7812.

> Note: The 60V and 12V parts are galvanic isolated.

> __*IMPORTANT! The 0V-power-level is connected to earth (PE). Using an oscilloscope can damage the circuit!*__

### Connector X1

| Pin | Cable Color | Name | Comment |
| --- | --- | --- | --- |
| 1 | wt | in b | connected to X2-1
| 2 | br | in a | connected to X2-2
| 3 | ye | out b | connected to ADo8 4
| 4 | gn | out a | connected to ADo8 1
| 5 |  |  | nc
| 6 |  | 12V | 12V 
| 7 |  | GND | GND

### Connector X2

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

##### Pin X2-7 - TX

With the TX pin a micro-controller can transmit serial data to the current loop as well switching the polarity.

With a continuos level of 12V (TX pin id open - pullup resistor lifts to 12V) the polarity of the current loop is in data transmitting state.

Pulsing (shortening and opening a switch to GND) the TX pin transmits data to the current loop with a 12V=40mA loop and 0V=open loop.

With a continuos level of 0V (TX pin is shorted to GND) the polarity of the current loop is reversed to signal the offline state. After pulsing a level of 0V for more than 0.5sec switches to this mode.

<img src="img/AGT_pulsing.png" width="578px">

Diagram - Data FLow TX: 2sec 0V - 3sec 12V - 3sec Pulsing - 3sec 0V

| Pin | ADo8 Pin | 12V (Pullup) | Pulsing | 0V (connected to GND) |
| --- | --- | --- | --- | --- |
| State | | Active, no Data | Transmitting Data | Offline
| X2-3 | 4 | +60V | +60V / 0V | -60V
| X2-4 | 1 | -60V | -60V / 0V | +60V

The TX-pin uses a pullup resistor. Use a NPN transistor to GND for transmitting data and change state.

##### Pin Pin X2-6 - RX

| Closed Loop (40mA) | Open Loop |
| --- | --- |
| 12V | 0V

The RX-pin uses a pullup resistor of 5.6kOhm.

If a connector is plugged in into ADo8, the RX signal is hold to 12V if TX is pulsing. If connector is not plugged in, the RX follows the TX signal.

