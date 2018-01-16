There is default Arduino code under the folder `default_peachybots_arduino`.

This is an a ROS node that communicates with the motors and integrates information from other basic sensors.

You can add to the code and re-upload it to add your own sensors.

## Motor Controller Connections

The motor controller is connected like this:

[Photo here]

-----------------------------
`1. Hall Sensor 1 - Green  = Quadrature encoding signal 1 `
`2. Hall Sensor 2 - Blue   = Quadrature encoding signal 2`
`3. 5V out        - None   = Power from controller recommend not using`
`4. Enable        - Yellow = Enables motor controller is set to 5v`
`5. Signal        - None   = Less accurate encoding recommend not using`
`6. Direction     - Orange = 0v or 5v controls direction of the wheel`
`7. Speed         - Purple = PWM signal 0v - 5v determines the speed of the wheel`
`8. GND           - Gray   = Ground`
------------------------------ 

## They ship connected to the following pins
### Left Wheel Header
`1. Green  = D15`
`2. Blue   = D16`
`3. No Connection`
`4. Yellow = D19`
`5. No Connection`
`6. Orange = D7`
`7. Purple = D9`
`8. Gray   = GND`


### Right Wheel Header
`1. Green  = D17`
`2. Blue   = D18`
`3. No Connection`
`4. Yellow = D20`
`5. No Connection`
`6. Orange = D8`
`7. Purple = D10`
`8. Gray   = GND`
