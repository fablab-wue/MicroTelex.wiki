# Teletype Electronic

### Simple Current Loop Interface with Selected Components

![](img/IMG_0027.jpg)

This design based on the circuit [above](Electronic_SCL_Std) but with a dedicated opto coupler the electronic can simplified. This design allows also a voltage source of 120V.

> __*Status: tested and working*__

<img src="img/E_LOOP_SCL_SEL.png" width="599px">  

> Note: The bridge rectifier can be skipped if you are sure you do not change poles!

#### Components

##### Bridge Rectifier:
- any with Vrrm>200V and I>100mA

##### Opto coupler Receiver:
- PC817, LTV817 (Vce=35, CTR>50%)
- any opto coupler with CTR>50%

##### Opto coupler Transmitter:
- TLP627 (Darlington, Vce=__300V__, CTR=1000%)
- PC725 (Darlington, Vce=__300V__, CTR=1000%, __different pinout__)

#### PCB Layout Example

![](img/IMG_0036.jpg)

![](img/IMG_0017.jpg)
![](img/IMG_0019.jpg)

The following schematics is identical but the components are replaced for  a better layout on the PCB.

<img src="img/E_LOOP_SCL_SEL2.png" width="400px">  
