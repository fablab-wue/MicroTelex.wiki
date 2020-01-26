# ESP Pins

### ESP8266 Pinout on Board 'Wemos D1 mini (pro)':

<img src="img/WemosD1mini.jpg" width="240px" align="right">

| Function | Name | GPIO | Comment |
| --- | --- | --- | --- |
| TX | D3 | 0 | with pullup, boot
| RX | D2 | 4
| Relay | D1 | 5 | high active
| LED | D4 | 2 | low active, board LED to Vcc
| SW | D0 | 16 | no internal pullup
| Free | D6...D8, A0 | 12...13, 15, A0

### ESP32 Pinout on Board 'NodeMCU-32S':

<img src="img/NodeMCU-32S.jpg" width="240px" align="right">
<img src="img/ESP32wrover.jpg" width="240px" align="right">

| Function | GPIO | Comment |
| --- | --- | --- |
| TX | 0 | with pullup, boot, board Button
| RX | 5
| Relay | 4 | high active
| LED | 2 | high active, board LED to GND
| Free | (9...10), 12...19, 21...27, 32...35, (36, 39)
| NotUse | 1, 3, 6..8, (9...10), 11, (36, 39)

*Note: () = depends on board*

# Current-Loop-Interface

![](img/TelexSchematics.png)
