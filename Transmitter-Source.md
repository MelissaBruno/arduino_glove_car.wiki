Transmitter.ino is a basic class to transmit one char command that is determined by the change in voltage caused by each flex sensor.

For communication, the transmitter pin is defined within the setup function, and the library is initialized.
```
vw_set_tx_pin(12);      //Transmitter pin
vw_setup(4000);         //Initialized the library, bits/sec
```

With the loop function we are monitoring the values from both the flex sensors. To control the car, we are looking to see if the sensors are fully stretched out, closed into a fist, somewhere in between, or if only the thumb is being flexed. The value of the char `controller` will be set depending on these values.

That value is then sent with `vw_send` and `vw_wait_tx` pauses the program until the entire message has been sent.

```
vw_send((uint8_t *)controller, strlen(controller));
vw_wait_tx();
```