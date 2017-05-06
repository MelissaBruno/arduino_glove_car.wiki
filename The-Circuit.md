# Glove

One terminal on each flex sensor connects to the 5V power supply, and the opposite terminals connect to ground via 1k ohm pull-down resistors. Place wires between each flex sensor and their resistors. Connect on wire to the Arduino's analog input A4 and the other one to A5.

For the RF transmitter, connect the Vcc and Gnd pins, and the data pin to the Arduino's digital pin 12.

Additionally, for better communication range, solder a wire to the antenna pin. Without the antenna, the transmitter and receiver usually need to be within centimeters of each other. However, one an antenna is attached ~10 meters can be achieved.

<p align="center">
<b>Schematic for the Glove</b>
<br>
<img src="https://github.com/MelissaBruno/arduino_glove_car/blob/master/Media/glove_schematic.png?raw=true">
</p>

# Car



<p align="center">
<b>Schematic for the Car</b>
<br>
<img src="https://github.com/MelissaBruno/arduino_glove_car/blob/master/Media/car_schematic.png?raw=true">
</p>