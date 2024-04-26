

IMU ICM - 20948 Connections


<img src="https://github.com/Embedded-Systems-Team/Project-Demo/blob/master/documents/icm.jpg" width="300" height="300">


| IMU | MBED                            |
|-----|---------------------------------|
| gnd | gnd                             |
| Vin | Vout (3.3V)                     |
| DA  | p28                             |
| CL  | p27                             |
| ADO | gnd (use alternate I2C address) |

Wiring for Sparkfun Class D audio amp breakout board  (TPA2005D1)

<img src="https://github.com/Embedded-Systems-Team/Project-Demo/blob/master/documents/_scaled_classdbreakout.jpg" width="300" height="300">

<img src="https://github.com/Embedded-Systems-Team/Project-Demo/blob/master/documents/pcbspeaker.jpg" width="300" height="300">

| MBED                 | TPA2005D1         | Speaker |
|----------------------|-------------------|---------|
| gnd                  | pwr - (gnd), in - |         |
| Vout (3.3V)          | pwr +             |         |
| p21                  | in +              |  +      |
|                      | out +             | -       |
|                      | out -             |         |


RGB LEDs


<img src="https://github.com/Embedded-Systems-Team/Project-Demo/blob/master/documents/rgb%20led.png" width="300" height="300">



| MBED  | LED 1 |
|-------|-------|
| p23   | 3    (330 ohms resistor in series) |
| GND   | 2     |

| MBED  | LED 2 |
|-------|-------|
| p22   | 1   (330 ohms resistor in series)  |
| GND   | 2     |


Breadboard wiring 

<img src="https://github.com/Embedded-Systems-Team/Project-Demo/blob/master/documents/breadboard%20wiring.jpg" width="300" height="300">


