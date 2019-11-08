In the following the schematic on breadboards is shown. Unfortunately it has become quite confusing. Therefore a table with the connections is inserted below.

![CaravanPi - circuit diagram](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/CaravanPi_Steckplatine.png)


<table border="1" cellpadding="5" cellspacing="0" bordercolor="#000000">
  <tr>
    <th bgcolor="#66CCFF" scope="col">WiringPi</th>
    <th bgcolor="#FFCC00" scope="col">Banana Pi</th>
    <th bgcolor="#CC3366" scope="col">Raspberry Pi</th>
    <th bgcolor="#CCCCCC" scope="col">Pin</th>
    <th bgcolor="#CCCCCC" scope="col">Pin</th>
    <th bgcolor="#CC3366" scope="col">Raspberry Pi</th>
    <th bgcolor="#FFCC00" scope="col">Banana Pi</th>
    <th bgcolor="#66CCFF" scope="col">WiringPi</th>
    </tr>
  <tr>
    <td align="right">-</td>
    <td align="right">+ 3,3 V</td>
    <td align="right">+ 3,3 V</td>
    <th bgcolor="#FF9900">1</th>
    <th bgcolor="#FF0000">2</th>
    <td>+ 5 V</td>
    <td>+ 5 V</td>
    <td>-</td>
    </tr>
  <tr>
    <td align="right">8</td>
    <td align="right">PB 21</td>
    <td align="right">(SDA1) GPIO 2</td>
    <th bgcolor="#00CC00">3</th>
    <th bgcolor="#FF0000">4</th>
    <td>+ 5 V</td>
    <td>+ 5 V</td>
    <td>-</td>
    </tr>
  <tr>
    <td align="right">9</td>
    <td align="right">PB 20</td>
    <td align="right"> (SCL1) GPIO 3</td>
    <th bgcolor="#00CC00">5</th>
    <th bgcolor="#666666">6</th>
    <td>GND</td>
    <td>GND</td>
    <td>-</td>
    </tr>
  <tr>
    <td align="right">7</td>
    <td align="right">PI 03</td>
    <td align="right">(GPIO_GCLK) GPIO 4</td>
    <th bgcolor="#00CC00">7</th>
    <th bgcolor="#00CC00">8</th>
    <td>GPIO 14 (TXD0)</td>
    <td>PH 00</td>
    <td>15</td>
    </tr>
  <tr>
    <td align="right">-</td>
    <td align="right">GND</td>
    <td align="right">GND</td>
    <th bgcolor="#666666">9</th>
    <th bgcolor="#00CC00">10</th>
    <td>GPIO 15 (RXD0)</td>
    <td>PH 01</td>
    <td>16</td>
    </tr>
  <tr>
    <td align="right">0</td>
    <td align="right">PI 19</td>
    <td align="right"> (GPIO_GEN0) GPIO 17</td>
    <th bgcolor="#00CC00">11</th>
    <th bgcolor="#00CC00">12</th>
    <td>GPIO 18 (GPIO_GEN1)</td>
    <td>PH 02</td>
    <td>1</td>
    </tr>
  <tr>
    <td align="right">2</td>
    <td align="right">PI 18</td>
    <td align="right"> (GPIO_GEN2) GPIO 27</td>
    <th bgcolor="#00CC00">13</th>
    <th bgcolor="#666666">14</th>
    <td>GND</td>
    <td>GND</td>
    <td>-</td>
    </tr>
  <tr>
    <td align="right">3</td>
    <td align="right">PI 17</td>
    <td align="right"> (GPIO_GEN3) GPIO 22</td>
    <th bgcolor="#00CC00">15</th>
    <th bgcolor="#00CC00">16</th>
    <td>GPIO 23 (GPIO_GEN4)</td>
    <td>PH 20</td>
    <td>4</td>
    </tr>
  <tr>
    <td align="right">-</td>
    <td align="right">+ 3,3 V</td>
    <td align="right">+ 3,3 V</td>
    <th bgcolor="#FF6600">17</th>
    <th bgcolor="#00CC00">18</th>
    <td>GPIO 24 (GPIO_GEN5)</td>
    <td>PH 21</td>
    <td>5</td>
    </tr>
  <tr>
    <td align="right">12</td>
    <td align="right">PI 12</td>
    <td align="right">(SPI_MOSI) GPIO 10</td>
    <th bgcolor="#00CC00">19</th>
    <th bgcolor="#666666">20</th>
    <td>GND</td>
    <td>GND</td>
    <td>-</td>
    </tr>
  <tr>
    <td align="right">13</td>
    <td align="right">PI 13</td>
    <td align="right">(SPI_MISO) GPIO 9</td>
    <th bgcolor="#00CC00">21</th>
    <th bgcolor="#00CC00">22</th>
    <td>GPIO 25 (GPIO_GEN6)</td>
    <td>PI 16</td>
    <td>6</td>
    </tr>
  <tr>
    <td align="right">14</td>
    <td align="right">PI 11</td>
    <td align="right">(SPI_SLCK) GPIO 11</td>
    <th bgcolor="#00CC00">23</th>
    <th bgcolor="#00CC00">24</th>
    <td>GPIO 8 (SPI_CE0_N)</td>
    <td>PI 10</td>
    <td>10</td>
    </tr>
  <tr>
    <td align="right">-</td>
    <td align="right">GND</td>
    <td align="right">GND</td>
    <th bgcolor="#666666">25</th>
    <th bgcolor="#00CC00">26</th>
    <td>GPIO 7 (SPI_CE1_N)</td>
    <td>PI 14</td>
    <td>11</td>
    </tr>
  <tr>
    <td align="right">&nbsp;</td>
    <td align="right">&nbsp;</td>
    <td align="right">(nur f&uuml;r I2C) ID_SD</td>
    <th>27</th>
    <th>28</th>
    <td>ID_SC (nur f&uuml;r I2C)</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td align="right">&nbsp;</td>
    <td align="right">&nbsp;</td>
    <td align="right">GPIO 5</td>
    <th bgcolor="#00CC00">29</th>
    <th bgcolor="#666666">30</th>
    <td>GND</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td align="right">&nbsp;</td>
    <td align="right">&nbsp;</td>
    <td align="right">GPIO 6</td>
    <th bgcolor="#00CC00">31</th>
    <th bgcolor="#00CC00">32</th>
    <td>GPIO 12</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td align="right">&nbsp;</td>
    <td align="right">&nbsp;</td>
    <td align="right">GPIO 13</td>
    <th bgcolor="#00CC00">33</th>
    <th bgcolor="#666666">34</th>
    <td>GND</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td align="right">&nbsp;</td>
    <td align="right">&nbsp;</td>
    <td align="right">GPIO 19</td>
    <th bgcolor="#00CC00">35</th>
    <th bgcolor="#00CC00">36</th>
    <td>GPIO 16</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td align="right">&nbsp;</td>
    <td align="right">&nbsp;</td>
    <td align="right">GPIO 26</td>
    <th bgcolor="#00CC00">37</th>
    <th bgcolor="#00CC00">38</th>
    <td>GPIO 20</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td align="right">&nbsp;</td>
    <td align="right">&nbsp;</td>
    <td align="right">GND</td>
    <th bgcolor="#666666">39</th>
    <th bgcolor="#00CC00">40</th>
    <td>GPIO 21</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
  </tr>
  </table>