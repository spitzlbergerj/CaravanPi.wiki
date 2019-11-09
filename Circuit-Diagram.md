In the following the schematic on breadboards is shown. Unfortunately it has become quite confusing. Therefore a table with the connections is inserted below.

![CaravanPi - circuit diagram](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/CaravanPi_Steckplatine.png)

<table border="1" cellspacing="0" cellpadding="5">
<tbody>
<tr>
<th scope="col">&nbsp;</th>
<th scope="col">&nbsp;</th>
<th scope="col">Raspberry Pi</th>
<th scope="col">Pin</th>
<th scope="col">Pin</th>
<th scope="col">Raspberry Pi</th>
<th scope="col">&nbsp;</th>
<th scope="col">&nbsp;</th>
</tr>
<tr>
<td align="right">&nbsp;</td>
<td align="right">&nbsp;</td>
<td align="right">+ 3,3 V</td>
<th>1</th>
<th>2</th>
<td>+ 5 V</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">&nbsp;</td>
<td align="right">I2C-Reihe (siehe unten)</td>
<td align="right">(SDA1) GPIO 2</td>
<th>3</th>
<th>4</th>
<td>+ 5 V</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">Anode Diode<br />1N4004&nbsp;</td>
<td align="right">I2C-Reihe (siehe unten)</td>
<td align="right">(SCL1) GPIO 3</td>
<th>5</th>
<th>6</th>
<td>GND</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">&nbsp;</td>
<td align="right">Daten 1-Wire<br />Temperatursensoren&nbsp;</td>
<td align="right">GPIO 4</td>
<th>7</th>
<th>8</th>
<td>GPIO 14)</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">&nbsp;</td>
<td align="right">&nbsp;</td>
<td align="right">GND</td>
<th>9</th>
<th>10</th>
<td>GPIO 15</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">Kathode Diode 1N4004&nbsp;</td>
<td align="right">Taster<br />Ein/Aus&nbsp;</td>
<td align="right">GPIO 17</td>
<th>11</th>
<th>12</th>
<td>GPIO 18</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">&nbsp;</td>
<td align="right">&nbsp;</td>
<td align="right">GPIO 27</td>
<th>13</th>
<th>14</th>
<td>GND</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">&nbsp;</td>
<td align="right">&nbsp;</td>
<td align="right">GPIO 22</td>
<th>15</th>
<th>16</th>
<td>GPIO 23</td>
<td>Taster Kalibrierung Lage</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">&nbsp;</td>
<td align="right">&nbsp;</td>
<td align="right">+ 3,3 V</td>
<th>17</th>
<th>18</th>
<td>GPIO 24</td>
<td>Taster ??</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">&nbsp;</td>
<td align="right">&nbsp;</td>
<td align="right">GPIO 10</td>
<th>19</th>
<th>20</th>
<td>GND</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">&nbsp;</td>
<td align="right">&nbsp;</td>
<td align="right">GPIO 9</td>
<th>21</th>
<th>22</th>
<td>GPIO 25</td>
<td>Bewegungsmelder OUT</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">&nbsp;</td>
<td align="right">&nbsp;</td>
<td align="right">GPIO 11</td>
<th>23</th>
<th>24</th>
<td>GPIO 8</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">&nbsp;</td>
<td align="right">&nbsp;</td>
<td align="right">GND</td>
<th>25</th>
<th>26</th>
<td>GPIO 7</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">&nbsp;</td>
<td align="right">&nbsp;</td>
<td align="right">ID_SD<br />(only for I2C HAT)</td>
<th>27</th>
<th>28</th>
<td>ID_SC<br />(only for I2C HAT)</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">&nbsp;</td>
<td align="right">HX711 CLK</td>
<td align="right">GPIO 5</td>
<th>29</th>
<th>30</th>
<td>GND</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">&nbsp;</td>
<td align="right">HX711 DAT</td>
<td align="right">GPIO 6</td>
<th>31</th>
<th>32</th>
<td>GPIO 12</td>
<td>
<p>Taster Kalibrierung Waage</p>
<p>&nbsp;</p>
</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">&nbsp;</td>
<td align="right">Taster Position Live&nbsp;</td>
<td align="right">GPIO 13</td>
<th>33</th>
<th>34</th>
<td>GND</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">&nbsp;</td>
<td align="right">&nbsp;</td>
<td align="right">GPIO 19</td>
<th>35</th>
<th>36</th>
<td>GPIO 16</td>
<td>LED Kalibrierung Lage&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">&nbsp;</td>
<td align="right">Buzzer Kalibrierung&nbsp;</td>
<td align="right">GPIO 26</td>
<th>37</th>
<th>38</th>
<td>GPIO 20</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td align="right">&nbsp;</td>
<td align="right">&nbsp;</td>
<td align="right">GND</td>
<th>39</th>
<th>40</th>
<td>GPIO 21</td>
<td>&nbsp;LED Bewegung</td>
<td>&nbsp;</td>
</tr>
</tbody>
</table>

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