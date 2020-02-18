# Teletype Electronic

### Regulated Current Loop Interface for full TW39

This example gives a full implementation of a TW39 interface with current loop regulation.

Only a power supply with 5V and >60V is needed. The 3V3 comes from the ESP board itself.

*Status: tested and working*
  
<img src="img/E_LOOP_REG.png" width="578px">  

> Note: TXD and RXD have to be inverted in software

> Note: For more examples of power supplys and protocol definitions see wiki in project [piTelex/wiki](https://github.com/fablab-wue/piTelex/wiki)

___

### Simple Current Loop Interface with Standard Components

This example is more simple but fit all you need to communicate with a teletype without a FSG (dialing device).

The teletype magnet current of 40mA is provided by resistors in line (potentiometer) and have to be calibrated to 40mA. In stead of making he power supply yourself, you can use a (historic) teletype test device and put this device in line at any position.

The ESP part and the teletype part are fully isolated from each other.

If need a relay to power on the teletype motor, use relay transistor parts from schematic above.

*Status: not fully tested yet*
  
<img src="img/E_LOOP_SIMPLE.png" width="599px">  

Opto coupler Receiver:
- PC817
- LTV817
- PC816
- LTV816
- any opto coupler with CTR >50%

___

### Simple Current Loop Interface with Selected Components (Variant 1)

TODO Drawing

##### Components

Bridge Rectifier:
- any with >80V

Opto coupler Receiver:
- PC817, LTV817
- any opto coupler with CTR >50%

Opto coupler Transmitter:
- TLP627 (Darlington, Vce:300V, CTR: 1000%)

___

### Simple Current Loop Interface with Selected Components (Variant 2)

TODO Drawing

##### Components

Opto coupler Receiver:
- PC814, LTV814
- TLP620, SFH620, SFH6206

Opto coupler Transmitter:
- xxx (AC, Vce:300V, CTR: )


### Double Current Loop (Doppelstrom)

TODO Drawing

##### Components

Opto coupler Receiver:
- PC817, LTV817
- any opto coupler with CRT >50%
  R=2x 10k serial + Diode

Opto coupler Transmitter:
- AQW210 (H-Bridge)
  R=1k at Vcc and GND, TODO

___

### V.10 Interface for TeKaDe FS200 / FS220

Interfacing to V.10 is simpler to build because only a 5 volt power supply is needed.

The ULN2003 is the best choice to interface the different voltage levels and to build an adapter for less than 3€ (plus ESP).

Some teletypes have an optional V.10 interface like the TeKaDe FS200Z / FS220Z. The V.10 definition is near to V.24 (RS-232) with a voltage limit of -6...6V.

The hack with the diodes is to loop back typed characters to FS200 (local echo). With this change and duplex switch set to HDx the own typed text is printed in red and the text from the ESP is printed in black.

For FS200Z / FS220Z images see [johanneskok.com](https://johanneskok.com/collection_rtty/FS200/examples/gallery-in-page.html)

*Status: partly tested*
  
<img src="img/E_V10.png" width="484px">  

> Note: TXD and RXD have to be NOT inverted in software. ONS have to be inverted

##### V.10 Definition

| Name | Pin* | Description |
| --- | --- | --- |
| D1 | 2 | Transmit data (teletype out)
| D2 | 3 | Receive data (teletype in)
| Betr.b. | 20 | If Telex is powered up, the "Beriebsbereit" (German for "ready for use") is set to +5V.
| S2 | 4 | If LIN-button (equal to AT-button on FSG) is pressed S2 is set to +5V and line communication is active.
| M2 | 5 | A rising edge (negative to positive) on M2 make a beep sound. Other dependencies to this pin are not known.
| ARQ | 17 | This is used to request a saved message from teletype (not used in this project).
| E* | 7, 9, 11, (12, 13, 14) | Ground

*) Pins on 25 pin Sub-D male plug.

___

# Additional Electronic

### Powering the ESP

<img src="img/E_POWER.png" width="193px">  

<img src="img/E_DC_DC.png" width="120px">  

___

### Relay
  
<img src="img/E_RELAY.png" width="392px">  

___

### Status LED
  
<img src="img/E_LED_AH.png" width="256px">  

<img src="img/E_LED_AL.png" width="256px">  

___

### Switch
  
<img src="img/E_SW.png" width="290px">  

