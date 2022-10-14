# Austrian AGT Hack for TW39

### Austrian AGT

An AGT is a converter to adapt a historic teletype with current loop (TW39) to a frequency shift keying station (ED1000).

The device contains of 
- regulated power supply (+60V, -60V and +12V)
- converter electronic (RX, TX)
- connector for a SEU-B device (ED1000 transceiver)
- ADo8 connector for teletype current loop
- power connector (Shuko) for teletype power
- ADo8 cable to station
- power cable to wall outlet

> Note: The 60V and 12V parts are galvanic isolated.

> __*IMPORTANT! The 0V-power-level is connected to earth (PE). Using an oscilloscope can damage the circuit!*__

### Connector X1

| Pin | Color | Name | Comment |
| --- | --- | --- | --- |
| 1 | wt | in b | connected to X2-1
| 2 | br | in a | connected to X2-2
| 3 | ye | out b | connected to ADo8 4
| 4 | gn | out a | connected to ADo8 1
| 5 |  |  | nc
| 6 |  | 12V | 12V 
| 7 |  | GND | GND

### Connector X2

| Pin | Color | SEU-B Pin | SEU-B Name | Comment |
| --- | --- | --- | --- | --- |
| 1 | wt | 3 | b | connected to X1-1
| 2 | br | 2 | a | connected to X1-2
| 3 | gn | 4 | T0 | GND
| 4 | ye | 4 | T+ | 12V
| 5 | gy | 4 | T- | GND
| 6 | rs | 4 | RX | from AGT to uC
| 7 | bl | 4 | TX | from uC to AGT
| 8 | rd | 4 | B+ | 12V 
| 9 | bk | 4 | B- | GND

##### Pin X2-7 - TX

With the TX pin a micro-controller can transmit serial data to the current loop.
With a continous level of 0V the polarity of the current loop is reversed to signal the idle state.

| Pin | ADo8 Pin | Open (12V) | Pulsing | Close (0V) |
| --- | --- | --- | --- | --- |
| State | | Active, no Data | Transmitting Data | Offline
| X2-3 | 4 | +60V | +60V / 0V | -60V
| X2-4 | 1 | -60V | -60V / 0V | +60V

<img src="img/AGT_pulsing.png" width="578px">

Timing TX: 0V - 12V - Pulsing - 0V

The TX-pin uses a pullup resistor. Use a transistor to GND to transmit.

##### Pin Pin X2-6 - RX

| Closed Loop (40mA) | Open Loop |
| --- | --- |
| 12V | 0V

The RX-pin uses a pullup resistor of 5.6kOhm.

If a connector is pluged in into ADo8, the RX signal is hold to 12V if TX is pulsing. If connector is not pluged in, the RX follows the TX signal.

> __*Status: tested and working*__
  
> Note: TXD and/or RXD have to be inverted in software in voltage converter


