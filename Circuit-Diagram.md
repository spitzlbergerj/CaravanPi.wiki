In the following the schematic on breadboards is shown. Unfortunately it has become quite confusing. Therefore a table with the connections is inserted below.

![CaravanPi - circuit diagram](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/CaravanPi_Steckplatine.png)

<table style="width: 747px;" border="1" cellspacing="0" cellpadding="5">
<tbody>
<tr>
<th style="width: 117px;" scope="col">&nbsp;</th>
<th style="width: 23px;" scope="col">&nbsp;</th>
<th style="width: 150px;" scope="col">&nbsp;</th>
<th style="width: 81px;" scope="col">Raspberry Pi</th>
<th style="width: 26px;" scope="col">Pin</th>
<th style="width: 26px;" scope="col">Pin</th>
<th style="width: 81px;" scope="col">Raspberry Pi</th>
<th style="width: 130px;" scope="col">&nbsp;</th>
</tr>
<tr>
<td style="width: 117px;" align="right">&nbsp;</td>
<td style="width: 23px;" align="right">&nbsp;</td>
<td style="width: 150px;" align="right">&nbsp;</td>
<td style="width: 81px;" align="right">+ 3,3 V</td>
<th style="width: 26px;">1</th>
<th style="width: 26px;">2</th>
<td style="width: 81px;">+ 5 V</td>
<td style="width: 130px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 117px;" align="right">
<p>Widerstand</p>
<p>gegen GND</p>
</td>
<td style="width: 23px;" align="right">&nbsp;</td>
<td style="width: 150px;" align="right">I2C-Reihe (siehe unten)</td>
<td style="width: 81px;" align="right">(SDA1) GPIO 2</td>
<th style="width: 26px;">3</th>
<th style="width: 26px;">4</th>
<td style="width: 81px;">+ 5 V</td>
<td style="width: 130px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 117px;" align="right">Widerstand gegen GND</td>
<td style="width: 23px;" align="right">Anode Diode<br />1N4004&nbsp;</td>
<td style="width: 150px;" align="right">I2C-Reihe (siehe unten)</td>
<td style="width: 81px;" align="right">(SCL1) GPIO 3</td>
<th style="width: 26px;">5</th>
<th style="width: 26px;">6</th>
<td style="width: 81px;">GND</td>
<td style="width: 130px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 117px;" align="right">&nbsp;</td>
<td style="width: 23px;" align="right">&nbsp;</td>
<td style="width: 150px;" align="right">Daten 1-Wire<br />Temperatursensoren&nbsp;</td>
<td style="width: 81px;" align="right">GPIO 4</td>
<th style="width: 26px;">7</th>
<th style="width: 26px;">8</th>
<td style="width: 81px;">GPIO 14)</td>
<td style="width: 130px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 117px;" align="right">&nbsp;</td>
<td style="width: 23px;" align="right">&nbsp;</td>
<td style="width: 150px;" align="right">&nbsp;</td>
<td style="width: 81px;" align="right">GND</td>
<th style="width: 26px;">9</th>
<th style="width: 26px;">10</th>
<td style="width: 81px;">GPIO 15</td>
<td style="width: 130px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 117px;" align="right">&nbsp;</td>
<td style="width: 23px;" align="right">Kathode Diode 1N4004&nbsp;</td>
<td style="width: 150px;" align="right">Taster<br />Ein/Aus&nbsp;</td>
<td style="width: 81px;" align="right">GPIO 17</td>
<th style="width: 26px;">11</th>
<th style="width: 26px;">12</th>
<td style="width: 81px;">GPIO 18</td>
<td style="width: 130px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 117px;" align="right">&nbsp;</td>
<td style="width: 23px;" align="right">&nbsp;</td>
<td style="width: 150px;" align="right">&nbsp;</td>
<td style="width: 81px;" align="right">GPIO 27</td>
<th style="width: 26px;">13</th>
<th style="width: 26px;">14</th>
<td style="width: 81px;">GND</td>
<td style="width: 130px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 117px;" align="right">&nbsp;</td>
<td style="width: 23px;" align="right">&nbsp;</td>
<td style="width: 150px;" align="right">&nbsp;</td>
<td style="width: 81px;" align="right">GPIO 22</td>
<th style="width: 26px;">15</th>
<th style="width: 26px;">16</th>
<td style="width: 81px;">GPIO 23</td>
<td style="width: 130px;">Taster Kalibrierung Lage</td>
</tr>
<tr>
<td style="width: 117px;" align="right">&nbsp;</td>
<td style="width: 23px;" align="right">&nbsp;</td>
<td style="width: 150px;" align="right">&nbsp;</td>
<td style="width: 81px;" align="right">+ 3,3 V</td>
<th style="width: 26px;">17</th>
<th style="width: 26px;">18</th>
<td style="width: 81px;">GPIO 24</td>
<td style="width: 130px;">Taster Kalibrierung Gasflaschen Waage</td>
</tr>
<tr>
<td style="width: 117px;" align="right">&nbsp;</td>
<td style="width: 23px;" align="right">&nbsp;</td>
<td style="width: 150px;" align="right">&nbsp;</td>
<td style="width: 81px;" align="right">GPIO 10</td>
<th style="width: 26px;">19</th>
<th style="width: 26px;">20</th>
<td style="width: 81px;">GND</td>
<td style="width: 130px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 117px;" align="right">&nbsp;</td>
<td style="width: 23px;" align="right">&nbsp;</td>
<td style="width: 150px;" align="right">&nbsp;</td>
<td style="width: 81px;" align="right">GPIO 9</td>
<th style="width: 26px;">21</th>
<th style="width: 26px;">22</th>
<td style="width: 81px;">GPIO 25</td>
<td style="width: 130px;">Bewegungsmelder OUT</td>
</tr>
<tr>
<td style="width: 117px;" align="right">&nbsp;</td>
<td style="width: 23px;" align="right">&nbsp;</td>
<td style="width: 150px;" align="right">&nbsp;</td>
<td style="width: 81px;" align="right">GPIO 11</td>
<th style="width: 26px;">23</th>
<th style="width: 26px;">24</th>
<td style="width: 81px;">GPIO 8</td>
<td style="width: 130px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 117px;" align="right">&nbsp;</td>
<td style="width: 23px;" align="right">&nbsp;</td>
<td style="width: 150px;" align="right">&nbsp;</td>
<td style="width: 81px;" align="right">GND</td>
<th style="width: 26px;">25</th>
<th style="width: 26px;">26</th>
<td style="width: 81px;">GPIO 7</td>
<td style="width: 130px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 117px;" align="right">&nbsp;</td>
<td style="width: 23px;" align="right">&nbsp;</td>
<td style="width: 150px;" align="right">&nbsp;</td>
<td style="width: 81px;" align="right">ID_SD<br />(only for I2C HAT)</td>
<th style="width: 26px;">27</th>
<th style="width: 26px;">28</th>
<td style="width: 81px;">ID_SC<br />(only for I2C HAT)</td>
<td style="width: 130px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 117px;" align="right">&nbsp;</td>
<td style="width: 23px;" align="right">&nbsp;</td>
<td style="width: 150px;" align="right">HX711 CLK</td>
<td style="width: 81px;" align="right">GPIO 5</td>
<th style="width: 26px;">29</th>
<th style="width: 26px;">30</th>
<td style="width: 81px;">GND</td>
<td style="width: 130px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 117px;" align="right">&nbsp;</td>
<td style="width: 23px;" align="right">&nbsp;</td>
<td style="width: 150px;" align="right">HX711 DAT</td>
<td style="width: 81px;" align="right">GPIO 6</td>
<th style="width: 26px;">31</th>
<th style="width: 26px;">32</th>
<td style="width: 81px;">GPIO 12</td>
<td style="width: 130px;">
<p>Taster Jetzt Waagrecht in Querrichtung</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td style="width: 117px;" align="right">&nbsp;</td>
<td style="width: 23px;" align="right">&nbsp;</td>
<td style="width: 150px;" align="right">Taster Position Live&nbsp;</td>
<td style="width: 81px;" align="right">GPIO 13</td>
<th style="width: 26px;">33</th>
<th style="width: 26px;">34</th>
<td style="width: 81px;">GND</td>
<td style="width: 130px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 117px;" align="right">&nbsp;</td>
<td style="width: 23px;" align="right">&nbsp;</td>
<td style="width: 150px;" align="right">&nbsp;</td>
<td style="width: 81px;" align="right">GPIO 19</td>
<th style="width: 26px;">35</th>
<th style="width: 26px;">36</th>
<td style="width: 81px;">GPIO 16</td>
<td style="width: 130px;">LED Kalibrierung Lage&nbsp;</td>
</tr>
<tr>
<td style="width: 117px;" align="right">&nbsp;</td>
<td style="width: 23px;" align="right">&nbsp;</td>
<td style="width: 150px;" align="right">Buzzer Kalibrierung&nbsp;</td>
<td style="width: 81px;" align="right">GPIO 26</td>
<th style="width: 26px;">37</th>
<th style="width: 26px;">38</th>
<td style="width: 81px;">GPIO 20</td>
<td style="width: 130px;">&nbsp;</td>
</tr>
<tr>
<td style="width: 117px;" align="right">&nbsp;</td>
<td style="width: 23px;" align="right">&nbsp;</td>
<td style="width: 150px;" align="right">&nbsp;</td>
<td style="width: 81px;" align="right">GND</td>
<th style="width: 26px;">39</th>
<th style="width: 26px;">40</th>
<td style="width: 81px;">GPIO 21</td>
<td style="width: 130px;">&nbsp;LED Bewegung</td>
</tr>
</tbody>
</table>

I2C-Bus

<table>
<tbody>
<tr>
<td>SDA</td>
<td>Widerstand<br />gegen GND</td>
<td>BME280-1</td>
<td>BME280-2</td>
<td>ADXL345</td>
<td>MCP23017-1</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>SCL</td>
<td>Widerstand<br />gegen GND</td>
<td>BME280-2</td>
<td>BME280-2</td>
<td>ADXL345</td>
<td>MCP23017-2</td>
<td>&nbsp;</td>
</tr>
</tbody>
</table>

1-Wire Sensors

<table>
<tbody>
<tr>
<td>Pin 1</td>
<td>+ 3,3 V</td>
<td>Widerstand<br /> gegen GPIO4</td>
<td>DS18B20 - 1<br />red</td>
<td>DS18B20 - 2<br />red</td>
<td>DS18B20 - 3<br />red</td>
</tr>
<tr>
<td>Pin 7</td>
<td>GPIO 4</td>
<td>Widerstand<br />gegen GND</td>
<td>DS18B20 - 1<br />yellow</td>
<td>DS18B20 - 2<br />yellow</td>
<td>DS18B20 - 3<br />yellow</td>
</tr>
<tr>
<td>Pin 9</td>
<td>GND</td>
<td>&nbsp;</td>
<td>DS18B20 - 1<br />black</td>
<td>DS18B20 - 2<br />black</td>
<td>DS18B20 - 3<br />black</td>
</tr>
</tbody>
</table>

<p>MCP 23017 - I2C-Address 20</p>
<table style="width: 594px;">
<tbody>
<tr>
<td style="width: 170px; text-align: right;"><strong>Connected to</strong></td>
<td style="text-align: center; width: 47px;"><strong>MCP23S17</strong></td>
<td style="width: 144px; text-align: right;"><strong>Connected to</strong></td>
<td style="text-align: center; width: 141px;" colspan="2"><strong>MCP23S17</strong></td>
<td style="width: 188px; text-align: left;"><strong>Connected to</strong></td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">GND</td>
<td style="text-align: center; width: 47px;">A2</td>
<td style="width: 144px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 76px;">VCC</td>
<td style="text-align: center; width: 65px;">GND</td>
<td style="width: 188px; text-align: left;">&nbsp;</td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">GND&nbsp;</td>
<td style="text-align: center; width: 47px;">A1</td>
<td style="width: 144px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 76px;">ITB</td>
<td style="text-align: center; width: 65px;">ITA</td>
<td style="width: 188px; text-align: left;">&nbsp;</td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">GND&nbsp;</td>
<td style="text-align: center; width: 47px;">A0</td>
<td style="width: 144px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 76px;">B0</td>
<td style="text-align: center; width: 65px;">A0</td>
<td style="width: 188px; text-align: left;">LED-VR Red</td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 47px;">Reset</td>
<td style="width: 144px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 76px;">B1</td>
<td style="text-align: center; width: 65px;">A1</td>
<td style="width: 188px; text-align: left;">LED-VR Green</td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 47px;">NC</td>
<td style="width: 144px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 76px;">B2</td>
<td style="text-align: center; width: 65px;">A2</td>
<td style="width: 188px; text-align: left;">LED-VR Blue</td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 47px;">NC</td>
<td style="width: 144px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 76px;">B3</td>
<td style="text-align: center; width: 65px;">A3</td>
<td style="width: 188px; text-align: left;">LED-VL Red</td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">&nbsp;SDA</td>
<td style="text-align: center; width: 47px;">SDA</td>
<td style="width: 144px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 76px;">B4</td>
<td style="text-align: center; width: 65px;">A4</td>
<td style="width: 188px; text-align: left;">LED-VL Green</td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">&nbsp;SCL</td>
<td style="text-align: center; width: 47px;">SCL</td>
<td style="width: 144px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 76px;">B5</td>
<td style="text-align: center; width: 65px;">A5</td>
<td style="width: 188px; text-align: left;">LED-VL Blue</td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">&nbsp;GND</td>
<td style="text-align: center; width: 47px;">GND</td>
<td style="width: 144px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 76px;">B6</td>
<td style="text-align: center; width: 65px;">A6</td>
<td style="width: 188px; text-align: left;">LED-Vo Red</td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">&nbsp;3.3 V</td>
<td style="text-align: center; width: 47px;">VCC</td>
<td style="width: 144px; text-align: right;">LED-Vo Blue</td>
<td style="text-align: center; width: 76px;">B7</td>
<td style="text-align: center; width: 65px;">A7</td>
<td style="width: 188px; text-align: left;">LED-Vo Green</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p>MCP 23017 - I2C-Address 21</p>
<table style="width: 594px;">
<tbody>
<tr>
<td style="width: 170px; text-align: right;"><strong>Connected to</strong></td>
<td style="text-align: center; width: 47px;"><strong>MCP23S17</strong></td>
<td style="width: 144px; text-align: right;"><strong>Connected to</strong></td>
<td style="text-align: center; width: 141px;" colspan="2"><strong>MCP23S17</strong></td>
<td style="width: 188px; text-align: left;"><strong>Connected to</strong></td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">GND</td>
<td style="text-align: center; width: 47px;">A2</td>
<td style="width: 144px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 76px;">VCC</td>
<td style="text-align: center; width: 65px;">GND</td>
<td style="width: 188px; text-align: left;">&nbsp;</td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">GND&nbsp;</td>
<td style="text-align: center; width: 47px;">A1</td>
<td style="width: 144px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 76px;">ITB</td>
<td style="text-align: center; width: 65px;">ITA</td>
<td style="width: 188px; text-align: left;">&nbsp;</td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">3.3&nbsp;V</td>
<td style="text-align: center; width: 47px;">A0</td>
<td style="width: 144px; text-align: right;">LED-HR Red&nbsp;</td>
<td style="text-align: center; width: 76px;">B0</td>
<td style="text-align: center; width: 65px;">A0</td>
<td style="width: 188px; text-align: left;">LED-HL Red</td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 47px;">Reset</td>
<td style="width: 144px; text-align: right;">LED-HR Green&nbsp;</td>
<td style="text-align: center; width: 76px;">B1</td>
<td style="text-align: center; width: 65px;">A1</td>
<td style="width: 188px; text-align: left;">LED-HL Green</td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 47px;">NC</td>
<td style="width: 144px; text-align: right;">LED-HR Blue&nbsp;</td>
<td style="text-align: center; width: 76px;">B2</td>
<td style="text-align: center; width: 65px;">A2</td>
<td style="width: 188px; text-align: left;">LED-HL Blue</td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 47px;">NC</td>
<td style="width: 144px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 76px;">B3</td>
<td style="text-align: center; width: 65px;">A3</td>
<td style="width: 188px; text-align: left;">LED-ZR Red</td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">&nbsp;SDA</td>
<td style="text-align: center; width: 47px;">SDA</td>
<td style="width: 144px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 76px;">B4</td>
<td style="text-align: center; width: 65px;">A4</td>
<td style="width: 188px; text-align: left;">LED-ZR Green</td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">&nbsp;SCL</td>
<td style="text-align: center; width: 47px;">SCL</td>
<td style="width: 144px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 76px;">B5</td>
<td style="text-align: center; width: 65px;">A5</td>
<td style="width: 188px; text-align: left;">LED-ZR Blue</td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">&nbsp;GND</td>
<td style="text-align: center; width: 47px;">GND</td>
<td style="width: 144px; text-align: right;">&nbsp;</td>
<td style="text-align: center; width: 76px;">B6</td>
<td style="text-align: center; width: 65px;">A6</td>
<td style="width: 188px; text-align: left;">LED-ZL Red</td>
</tr>
<tr>
<td style="width: 170px; text-align: right;">&nbsp;3.3 V</td>
<td style="text-align: center; width: 47px;">VCC</td>
<td style="width: 144px; text-align: right;">LED-ZL Blue</td>
<td style="text-align: center; width: 76px;">B7</td>
<td style="text-align: center; width: 65px;">A7</td>
<td style="width: 188px; text-align: left;">LED-ZL Green</td>
</tr>
</tbody>
</table>