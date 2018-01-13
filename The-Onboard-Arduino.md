There is default Arduino code under the folder `default_peachybots_arduino`.

This is an a ROS node that communicates with the motors and integrates information from other basic sensors.

You can add to the code and re-upload it to add your own sensors.

## Motor Controller Connections

The motor controller is connected like this:

[Photo here]

-----------------------------
1. Hall Sensor 1  = Quadrature encoding signal 1 
2. Hall Sensor 2  = Quadrature encoding signal 2
3. 5V out         = Power from controller recommend not using
4. Enable         = Enables motor controller is set to 5v
5. Signal         = Less accurate encoding recommend not using
6. Direction      = 0v or 5v controls direction of the wheel
7. Speed          = PWM signal 0v - 5v determines the speed of the wheel
8. GND            = Ground
------------------------------ 