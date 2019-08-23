The horizontal position of the caravan is determined by the 3 axis accelerometer. This shows the respective acceleration due to gravity for the axes x, y and z in m/s². Knowing that the maximum acceleration displayed per axis is approx. 10.3 m/s², these values can be used to determine the position angle for the longitudinal and transverse axes of the caravan.

Due to the dimensions of a medium to large caravan, the angles result in the respective corrections at the corners of the caravan, which are displayed there by means of RGB LEDs. In order to be able to perceive the displays inuitively, I have chosen the display color blue (= sky) for a too high position. A too low position of the corner is indicated as green (= meadow). A position close to the horizontal position is displayed as yellow (= attention as with traffic lights). The horizontal position itself is displayed as white. 

Due to the construction with a GPIO Extender, only the 8 mixed colors from the basic colors of the RGB LEDs can be used, since the Extender does not support PWM.

I have provided a total of 7 RGB LEDs on the caravan:

![LED states](https://github.com/spitzlbergerj/CaravanPi/blob/master/images/LED-Matrix.jpg)

In this illustration I have replaced the "white LED" with a "red LED" so that it can be perceived better. Red here means horizontal.

Four LEDs indicate the position at the four corners of the caravan. Two LEDs indicate the position of the caravan on the axis in transverse direction. And one LED indicates the position of the caravan on the drawbar in the longitudinal direction. 

The alignment of the caravan can be done as follows using these 7 LEDs:
- First, the caravan is brought into the horizontal position by lifting one of the tyres, e.g. with a [lifting cushion] (https://www.emukairlift.de/) in the transverse direction.
- The caravan is then brought into the horizontal position in both directions via the nose wheel in the longitudinal direction.
- Now the four corner steadies can be tensioned. The LEDS at the four corners will help.

The position determination is designed for caravans. However, it can certainly also be adapted for campers with minor modifications.