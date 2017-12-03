![](https://github.com/orcudy/portfolio/blob/master/images/medusa.jpg)

Medusa is a two-wheeled robot built on the Arduino platform capable of autonomously navigating mazes without touching any walls. Medusa consists of three primary subsystems: a sensing system, a control system, and a movement system.

1. The sensing system consists of three custom IR sensors placed on the front and on both sides of the robot.
2. The control system consists of a naive PID controller running on an Arduino Nano.
3. The movement system consists of two small DC motors connected to an H-bridge motor driver.

The IR sensor data is read and processed by the Arduino Nano, which then sends the appropriate signal to the H-bridge motor driver to control the speed of the motors.

To see Medusa in action, check out the following race footage:  http://bit.ly/demo-medusa.