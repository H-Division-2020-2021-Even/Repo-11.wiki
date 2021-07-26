MOTOR AND BATTERY SIZING 
# Battery sizing 
|SL.NO| Components |voltage|Quantity |Current consumed by per components| Total capacity|
|-----|------------|-------|---------|----------------------------------|---------------|
|1.|DC motor|1|5V|300mA|300mA|
|2.|Arduino|1|5V|100mA|100mA|
|3.|PIR Sensors|2|5V|5mA|10mA|
|4.|Transistor|1|5V|0.02mA|0.02mA|
|5.|LED bulb|2|5V|20mA|40mA|
|6.|Bread board|1|5V|500mA|500mA|

* > for 5V
* > current drawn= 100+300+10+40+0.02+500=950.02mA
* > FOS=1.2
* > total current=FOS * current drawn= 1.2*950=1.140A
* > no of hours=0.5hr
* > required Ah=no of hrs* total current=5*1.140=5.7Ah
* > therefore, we require 5.7 Ah 5V battery to run our device for 5hrs.


# Motor sizing
Density of cardboard=0.00069 g/mm^3

Density of aluminum=0.00271 g/mm^3

Volume of the box=900000 mm^3

Mass of the box=621 g

Volume of the linkages=3208 g

Total mass=3208 + 621 g= 3829 g= 3.829 kg

Force = (Mass)(g)=(3.829)*(9.8)=37.52 N

Torque = (Force)(Radius)=(37.52)(0.25)=9.38 Nm = 95.65 kg cm