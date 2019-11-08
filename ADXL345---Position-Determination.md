## Position Determination through a Triple-Axis Accelerometer

A 3-axis acceleration sensor is used to determine and display the position of the caravan. The Adafruit sensor has a very high sensitivity (< 1°). However, this is also needed because the actual tilt angles are quite small. With an 8 meter long caravan, for example, it must be possible to measure deviations of less than 5 cm at the corners.

![ADXL345 - Triple-Axis Accelerometer (+-2g/4g/8g/16g) w/ I2C/SPI](https://cdn-shop.adafruit.com/970x728/1231-00.jpg)

The sensor measures the acceleration due to gravity in three axes. Only two of the three axes are used to determine the position. The deviation angle is determined from the different acceleration values via a sinusoidal function. The actual deviation at the corners in cm can then be calculated from this, as long as the dimensions of the caravan and the distances of the sensor to the outer walls and to the axis are known. 

The difficulty in evaluating the sensor data lies precisely in the sensitivity of the sensor. This senses even the smallest vibrations. Even an activated freezer in the neighbouring room influences the sensor and can be measured. Since accuracy is required, however, the evaluation software must be able to ignore outliers and average them over a number of measurements. This is how the script is structured in CaravanPi.

There must also be a way to calibrate the sensor. With CaravanPi this is solved by a tactile switch. As soon as the caravan is horizontal, press the switch. The current sensor values are then stored as the values for "horizontal" and used in the future.

With the software in CaravanPi it is also possible to mark a current position in the transverse direction of the caravan as "temporarily horizontal". This makes it easier to use the LEDS for further alignment. This function can be used, for example, if the caravan cannot or should not be aligned horizontally to the last millimetre for one night. 

![](https://raw.githubusercontent.com/spitzlbergerj/CaravanPi/master/images/WindschiefeFlaeche-WinkelBerechnung.jpg)

The calculation of the current situation then follows the following approach:
If one goes the inclined plane abs_b steps in direction of the angle α, the height difference to the horizontal plane results so:

sin(α) = h_α / abs_b <=> h_α = abs_b * sin(α)

If you then go in the other direction, this difference in altitude is added:

h_β = abs_l * sin(β)

Then the result

sin(γ)= (h_α + h_β) / (√(abs_b2+ abs_l2))

This calculation makes the assumption that the area is the roof on a room with exactly rectangular base area and exactly vertical walls. The roof itself is then no longer a rectangle, but a parallelogram. This leads in the case of the caravan of course to an inaccuracy, which is negligible however.