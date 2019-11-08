## Position Determination through a Triple-Axis Accelerometer

A 3-axis acceleration sensor is used to determine and display the position of the caravan. The Adafruit sensor has a very high sensitivity. However, this is also needed because the actual tilt angles are quite small. With an 8 meter long caravan, for example, it must be possible to measure deviations of less than 5 cm at the corners.

![ADXL345 - Triple-Axis Accelerometer (+-2g/4g/8g/16g) w/ I2C/SPI](https://cdn-shop.adafruit.com/970x728/1231-00.jpg)

The sensor measures the acceleration due to gravity in three axes. Only two of the three axes are used to determine the position. The deviation angle is determined from the different acceleration values via a sinusoidal function. The actual deviation at the corners in cm can then be calculated from this, as long as the dimensions of the caravan and the distances of the sensor to the outer walls and to the axis are known. 