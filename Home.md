### Automatic infrared turret

This goal of this project is to track a heat signature denoted by infrared output.  To do this we are using several components working together for an entire solution.  The current version of the turret uses the following modules:

* IR sensor
    * Used to locate a heat signature.
* Bluetooth module
    * Used to control the state of the turret -- what it's allowed, or not allowed, to do at any time.
    * Doubles as a safety feature.
* Optical sensor
    * Used to find the distance to the heat signature.
* Motor shield + high-torque stepper motor
    * Used to rotate the turret on the horizontal axis.
* Servo motor
    * Used to control the elevation of the turret.
* Arduino Uno
    * Used to control all the modules connected to the turret.