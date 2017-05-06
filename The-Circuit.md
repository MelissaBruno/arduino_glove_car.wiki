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

To make it easier, assembling the car has been broken up into multiple parts and will require some soldering.

## Car Chassis

The chassis kit we got arrives in pieces. It will have simple instructions and was not too difficult to assemble, however [this YouTube video](https://www.youtube.com/watch?v=VHuOJ54YXaA&t=5s) can be helpful if the instructions are not clear.

## Adding Motor Shield

Adafruit's motor shield comes with headers that need to be soldered on. Break the headers into 6, 8, 8, and 10 groups and place in the Arduino inputs. Then, set your motorshield on top and solder each pin to the shield. The motor shield will be powered by the battery pack on the car chassis. Take the positive and negative wires coming out of the battery pack and insert them into the Vcc and ground pins on the same side of the shield as the analog inputs.

At the top of the motor shield are 5 terminals. Two are labeled "M1" and another set is "M2". These are where the power and ground for each motor can be connected. Because the DC motors are bidirectional, it does not matter which order they go in, you'll just have to slighty adjust the code if it's backwards from ours. Just make sure that both wires from one motors in in "M1" and the other is exclusively in "M2".

## Connecting Components

Once the motor shield is on the Arduino and connected to the DC motors, we need to solder on some wires for the inputs of our receiver module and ultrasonic sensor.

Solder wires to the Arduino's digital inputs 2, 7, and 8. After connecting the receiver and ultrasonic sensor to power and ground, connect digital input 2 to the receivers "data" pin, and 7 and 8 to the ultrasonic sensor's "TRIG" and "ECHO" pins, respectively.

<p align="center">
<b>Schematic for the Car</b>
<br>
<img src="https://github.com/MelissaBruno/arduino_glove_car/blob/master/Media/car_schematic.png?raw=true">
</p>