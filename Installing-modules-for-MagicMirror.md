For the operation of Magic Mirror as a display unit for CaravanPi, at least the following Magic Mirror modules are recommended. Additional modules can of course also be installed if required. An overview of existing Magic Mirror modules can be found in this [overview](https://github.com/MichMich/MagicMirror/wiki/3rd-party-modules)

The installation instructions for the modules can be found in the respective (linked) github Repository

# recommended 3rd-party modules for Magic Mirror
## [MMM Remote Control](https://github.com/Jopyth/MMM-Remote-Control)
This module for the Magic Mirror² allows you to quickly shutdown your mirror through a web browser. The website should work fine on any device (desktop, smart phone, tablet, ...). In addition, a whole range of configurations are possible via these modules.

![](https://github.com/Jopyth/MMM-Remote-Control/blob/master/.github/main.png) ![](https://github.com/Jopyth/MMM-Remote-Control/blob/master/.github/power.png)

## [MMM-SystemStats](spitzlbergerj/MMM-SystemStats)
This MagicMirror modules, shows the processor temperature, system load, available RAM, uptime and free disk space.

![](https://raw.githubusercontent.com/spitzlbergerj/MMM-SystemStats/master/img/MMM-SystemStats-line.jpg)

# necessary CaravanPi modules for Magic Mirror

The following modules were created:

- [MMM-CaravanPiClimate](https://github.com/spitzlbergerj/MMM-CaravanPiTemperature)
- [MMM-CaravanPiGasWeight](https://github.com/spitzlbergerj/MMM-CaravanPiGasWeight)
- [MMM-CaravanPiPosition](https://github.com/spitzlbergerj/MMM-CaravanPiPosition)
- [MMM-CaravanPiTemperature](https://github.com/spitzlbergerj/MMM-CaravanPiTemperature)

### MMM-CaravanPiClimate
The MMM-CaravanPiClimate module displays climate values from the BME280 sensors. The corresponding Python scripts in CaravanPi can be found in the CaravanPi/climate/ directory.

<img src="https://raw.githubusercontent.com/spitzlbergerj/MMM-CaravanPiTemperature/master/img/MMM-CaravanPiTemperature-Screendump-Boxlines.jpg">

### MMM-CaravanPiGasWeight
The MMM-CaravanPiGasWeight module displays measured values from the gas cylinder scale. The corresponding Python scripts in CaravanPi can be found in the CaravanPi/gas-weight/ directory.

<img src="https://raw.githubusercontent.com/spitzlbergerj/MMM-CaravanPiGasWeight/master/img/MMM-CaravanPiGasWeight-Screendump-Boxlines.jpg">

### MMM-CaravanPiPosition
The MMM-CaravanPiPosition module displays measured values and calculation results based on them from the ADXL345 position sensor. The corresponding Python scripts in CaravanPi are located in the CaravanPi/position/ directory.

<img src="https://raw.githubusercontent.com/spitzlbergerj/MMM-CaravanPiPosition/master/img/MMM-CaravanPiPosition-Screendump.jpg">


### MMM-CaravanPiTemperature
The MMM-CaravanPiTemperature module displays measured values from the DS18B20 wired thermal sensors. The corresponding Python scripts in CaravanPi can be found in the CaravanPi/temperature/ directory.

<img src="https://raw.githubusercontent.com/spitzlbergerj/MMM-CaravanPiTemperature/master/img/MMM-CaravanPiTemperature-Screendump-Boxlines.jpg">
