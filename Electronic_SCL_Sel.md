# Teletype Electronic

### Simple Current Loop Interface with Selected Components

This design based on the circuit [above](Electronic_SCL_Std) but with a dedicated opto coupler the electronic can simplified. This design allows also a voltage source of 120V.

<img src="img/E_LOOP_SCL_SEL.png" width="599px">  

#### Components

##### Bridge Rectifier:
- any with Vrrm>200V and I>100mA

##### Opto coupler Receiver:
- PC817, LTV817 (Vce=35, CTR>50%)
- any opto coupler with CTR>50%

##### Opto coupler Transmitter:
- TLP627 (Darlington, Vce=300V, CTR=1000%)

#### PCB Layout

The following schematics is identical but the components are replaced for  abetter layout on the PCB.

<img src="img/E_LOOP_SCL_SEL2.png" width="400px">  
