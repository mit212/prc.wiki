# Arduino Wiring Notes
## Occupied Pins
The following pins are occupied on your robot's Arduino  
0,1      - Serial communication  
4        - Motor Driver Output Enable  
5,6      - Encoder channel select pins  
7,8      - Motor Driver Direction  
9,10     - Motor Driver PWM  
11,12,13 - SPI communication with Encoders  
A0, A1   - Motor Current Feedback  
12       - Motor Fault Signal (overlaps with SPI, a motor fault will likely knock encoders offline)  
  
This means 2,3 and A2-5 are all fair game for GPIO. They should all be able to be used with the ServoTimer2 library to drive servos.  
  
## ServoTimer2 Library
The recommended servo library is <https://github.com/mit212/ServoTimer2>.  The normal Arduino library conflicts with the motor driver shield, and will not work properly.  This is due to both libraries needing to use one of the Arduino's timers, and both being hard-coded to use Timer1.  ServoTimer2 however, as its name suggests, uses Timer2.  It can handle up to 8 servos on generic pins (not just the PWM pins), and should function like a drop-in replacement for the ordinary Servo library.  
  
Note that, just like using the Servo library tries to disable PWM ( `analogWrite( )` ) on pins 9 and 10, using the ServoTimer2 library will disable PWM on pins 3 and 11.