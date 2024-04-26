IMU ICM - 20948 Connections

| IMU | MBED                            |
|-----|---------------------------------|
| gnd | gnd                             |
| Vin | Vout (3.3V)                     |
| DA  | p28                             |
| CL  | p27                             |
| ADO | gnd (use alternate I2C address) |

Wiring for Sparkfun Class D audio amp breakout board  (TPA2005D1)


| MBED                 | TPA2005D1         | Speaker |
|----------------------|-------------------|---------|
| gnd                  | pwr - (gnd), in - |         |
| Vout (3.3V)          | pwr +             |         |
| p21                  | in +              |  +      |
|                      | out +             | -       |
|                      | out -             |         |


RGB LEDs

| MBED  | LED 1 |
|-------|-------|
| p23   | 3    (330 ohms resistor in series) |
| GND   | 2     |

| MBED  | LED 2 |
|-------|-------|
| p23   | 1   (330 ohms resistor in series)  |
| GND   | 2     |



