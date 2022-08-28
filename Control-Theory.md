# PID

Proportional-Integral-Derivative (PID) Controllers are widely used in FRC. A PID Controller is used to get from Sensor Position A to Sensor Position B quickly, but without overshooting the target position. The formula for a PID controller is:

![](https://miro.medium.com/max/1206/1*h-e5l4pzsM1_fsETVIsZJA.png)

Where kP, kI, and kD are tuning constants and e is the error at time t. For a really good explanation on how each part of the PID formula works, watch [this video](https://www.youtube.com/watch?v=4Y7zG48uHRo) by MIT.

## Programming a PID Controller

You can find the source code for our PID controller in the src/..../util/OrbitPID.java. To create a PID controller, create an OrbitPID object with your three constant values.

```java
private double kP = 0.0;
private double kI = 0.0;
private double kD = 0.0;

private OrbitPID controller = new OrbitPID(kP, kI, kD);
``` 

Remember to actually pass your tuned constants, not just zeros. When you want to calculate your PID output, call the calculate function and pass the target position and your current position.

# Robot Characterization