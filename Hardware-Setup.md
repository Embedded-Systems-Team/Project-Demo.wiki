

IMU ICM - 20948 Connections

[https://github.com/Embedded-Systems-Team/Project-Demo/blob/master/documents/icm.jpg](ICM 20948)

| IMU | MBED                            |
|-----|---------------------------------|
| gnd | gnd                             |
| Vin | Vout (3.3V)                     |
| DA  | p28                             |
| CL  | p27                             |
| ADO | gnd (use alternate I2C address) |

Wiring for Sparkfun Class D audio amp breakout board  (TPA2005D1)

![TPA2005D1](https://github.com/Embedded-Systems-Team/Project-Demo/blob/master/documents/_scaled_classdbreakout.jpg)
![Speaker](https://github.com/Embedded-Systems-Team/Project-Demo/blob/master/documents/pcbspeaker.jpg)

| MBED                 | TPA2005D1         | Speaker |
|----------------------|-------------------|---------|
| gnd                  | pwr - (gnd), in - |         |
| Vout (3.3V)          | pwr +             |         |
| p21                  | in +              |  +      |
|                      | out +             | -       |
|                      | out -             |         |


RGB LEDs
![RBG LEDs](https://github.com/Embedded-Systems-Team/Project-Demo/blob/master/documents/rgb%20led.png)

| MBED  | LED 1 |
|-------|-------|
| p23   | 3    (330 ohms resistor in series) |
| GND   | 2     |

| MBED  | LED 2 |
|-------|-------|
| p23   | 1   (330 ohms resistor in series)  |
| GND   | 2     |


![Circuit Diagram](https://github.com/Embedded-Systems-Team/Project-Demo/blob/master/documents/cir%20diagram.jpg) with <width="100" height="100">




