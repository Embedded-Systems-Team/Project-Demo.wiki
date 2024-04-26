
## Accelerometer System Modelling

The accelerometer model is used to estimate the tilt angles ϕ (phi) and Θ (theta), representing Roll and Pitch, respectively. The formulas for the angles are as follows:

- Roll angle (ϕ):

$$ϕ = atan2(ay, sqrt(ax^2 + az^2))$$

- Pitch angle (Θ):

$$Θ = atan2(-ax, sqrt(ay^2 + az^2))$$


`ax,` `ay,` and `az` are the accelerometer readings along the X, Y, and Z axes, respectively.

## Gyroscope System Modelling

The gyroscope provides the angular rate, which can be integrated to estimate the angles. The gyroscope system modeling involves the following equations:

- Angular rate estimation for Pitch angle (Θ):

$$ϕ_{dot} = cos(ϕ_{t-1}) * ωy - sin(ϕ_{t-1}) * ωz$$

- Angle estimation for Roll angle (ϕ):
$$ϕ_{dot} = ωx + sin(ϕ_{t-1}) * tan(Θ_{t-1}) * ωy + cos(ϕ_{t-1}) * tan(Θ_{t-1}) * ωz$$


`ωx,` `ωy,` and `ωz` are the gyroscope readings around the X, Y, and Z axes, respectively.

## Complementary Filter

A complementary filter combines the accelerometer and gyroscope readings to calculate a more accurate tilt angle. It fuses the two sensor data streams by applying a low-pass filter to the accelerometer readings and a high-pass filter to the gyroscope readings.

- Filter implementation:


`α` is the filter coefficient tuned to 0.8, `Δt` is the sampling period.


<img src="https://github.com/Embedded-Systems-Team/Project-Demo/blob/master/documents/signal%20processing.jpg" width="300" height="300">









