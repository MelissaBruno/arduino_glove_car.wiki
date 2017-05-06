## Controlling the Car

Under setup, we utilize the VirtualWire library very much like we did in the transmitter code.

```
vw_set_rx_pin(2);         //Receiver pin
vw_setup(4000);           //Initialize library, bits/sec
vw_rx_start();            //Start monitoring of the reception of data
```

Then, starting at line 41, the last message recieved is copied into the array `buf`, and `buflen` contains the size of the array. When `vw_get_message` is called, it will return true if the number of bytes read matches the number of bytes copied. It will return false if the size does not match, indicating that the message appear to have been corrupt.

If `vw_get_message` does return true, we then read the value of the `buf` array. Depending on it's value (0, 1, 2, 3, or 4) different actions will occur. For instead, if a "4" is received, it will call the `turnRight()` function on the car.

## Using the Ultrasonic Sensor

Next, the car needs to stop if it detects an object within a certain distance in front of it.

At the beginning of the code, we defined a pin for `TRIG` and `ECHO`. To detect an object, we need to set the `TRIG` pin to HIGH for a small period of time, 10 microseconds. This will send out an 8 cycle sonic burst the travels at the speed of sounds and is received by the `ECHO` pin.

```
digitalWrite(TRIG_PIN, HIGH);
delayMicroseconds(10);
digitalWrite(TRIG_PIN, LOW);
```

The function `pulseIn` reads the `ECHO` pin and we set it to the variable `duriation`. With that, we calculate the distance.

```
duration = pulseIn(ECHO_PIN, HIGH);
distance= duration*0.034/2;
```

If a "0" is being recieved, the car moves forward. However, if the value of `distance` is less than 10 (~six inches), then it will not have the option to move forward. The controller will have to reverse or move left or right.