Welcome to the BAE305-SP25-Lab9 wiki!
# Lab Report for Lab 9 of BAE 305 Spring 2025
# Lab 9: Take Control - The PID Feedback Controller
* By: McKenzie Pickard and Philip Caldbeck
* 9 April 2025

# Summary
The goal of this lab was to design and test a PID (Proportional-Integral-Derivative) control system that allows a robot to maintain a specific distance from an object or wall using an ultrasonic sensor. The system was implemented on an Arduino microcontroller using the PID_v2 library, which processed distance measurements and adjusted the robot’s motor speeds based on feedback.

During the lab, students programmed the PID controller, tuned the gain values (Kp, Ki, Kd), and used real-time sensor input to control the robot's movement. The lab was divided into three main sections: first, implementing the basic PID functionality; second, adjusting the robot to move forward or backward to maintain a target distance; and third, enabling the robot to follow along a wall by independently controlling the left and right wheel speeds. The result was a robot that could operate autonomously while maintaining or adjusting its position, demonstrating key concepts of feedback control in robotics.

## Materials
* SparkFun Inventor's Kit:
   * RedBoard
   * Ultrasonic Sensor
   * Two Motors
   * 2 Wheels
   * Motor Driver
   * Velcro 
   * Battery Pack
   * Binder clip
* 4 AA Batteries
* A Computer running Arduino IDE, and Chrome Browser.

# Assembly Procedure
### Part 1 - PID Use
* Open Arduino IDE and install the PID_v2 Library under Tools>ManageLibraries. Search up PID_v2 created by Brett Beauregard.
* Open the robot sketch previously used in Lab 8. Make sure the robot is the same as the **Figure 1**.
* Include the library (#include <PID_V2.h>
* Define the setpoint, measurement, output, Kp, Ki, and Kd variables as type double. The Kp, Ki, setpoint, and Kd values can be set to arbitrary values for now: 
~~~~
double measurement;
double output;
double setpoint = 15;
double Kp = 5;
double Ki = 10;
double Kd = 1;
~~~~
* Before the setup function, create the PID instance: PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT); The & symbol means that these variables are pointers. 
* In the setup function, initialize the PID: 
~~~~
myPID.SetTunings(Kp,Ki,Kd);
myPID.SetMode(AUTOMATIC);
~~~~
* In the loop function, obtain the distance and then run the PID: myPID. Compute(); The line will compute the output of the PID according to the tuning and inputs and write the output to its pointer. You can set the measurement value equal to the distance in the loop function before running the PID. 
* Write the setpoint, measurement, and output values to the serial port to verify the operation:
~~~~
  Serial.print(setpoint);
  Serial.print(" ");
  Serial.print(measurement);
  Serial.print(" ");
  Serial.println(output);
~~~~
*At this point, instead of the code reading the distance from the robot sensor, you should be seeing the setpoint, measurement, and output values running through the output section instead. 

### Part 2 - Keep Your Distance
* Write a function that indicates the robot to move back or forward depending on the measured distance. 
* The PID library returns an output value ranging from 0 to 255. Create a function that uses this output to control the robot's movement—determining both the direction (forward or backward) and the speed (fast or slow).
* Use the map function and assign the speed of the motors a value between -255 to 255. 
~~~~
// (map(variable, minValue, maxValue,newminValue, newmaxValue))

int speed = (map(output, 0, 255, -255, 255));
~~~~
* Edit your system by modifying Kp, Ki, and Kd. 


## Test Procedures
* Part 1 should still be able to detect if the robot sensor is within 10 cm or not while measuring the values for setpoint, measurement, and output. 
* In part 2, if you are having trouble with trying to write the code, try an if, else if, else statement as a basis. 

# Results

**Figure 1: Robot Wiring Schematic**

<img src="https://github.com/user-attachments/assets/fac43cb7-f46f-45b1-a4e9-e047c8d9f339" width="700" height="500">

**Full Code from Part 1 and Part 2**
* It is in the repository labeled "JarrosRoboCodeFifiVersion_copy_20250402163415.ino"

# Discussion
After much tuning of the Proportional, Integral, and Derivative (PID) gains, we arrived at the following parameters which we would recommend to use:

P = 5

I = 10

D = 1
As set in this portion of the "JarrosRoboCodeFifiVersion_copy_20250402163415.in" code:
````
double Kp = 5;                //The gain for the Proportional part of the PID
double Ki = 10;               //The gain for the Integral part of the PID
double Kd = 1;                //The gain for the Derivative part of the PID
````
This created a smooth and responsive robot.

# Conclusion

In this lab, we were tasked with implementing and tuning a PID feedback controller, which is an extremely useful ability in control systems and robotics. We used an unltrasonic sensory in conjunction with an Arduino microcontroller to create a robotic car capable of measuring and responding to real-time distance measurements. As the robot took data via the ultrasonic sensor, the Arduino microcontroller would relay this information through the PID controller to alter the motor direction and speed to maintain a predetermined distance from any object. By careful tuning of the proportional, intergral, and derivative gains, we observed how each parameter influences the responsivenss, stability, and accuracy of the system.

A key takeaway from this lab was the importance of feedback in autonomous systems. The PID controller enabled our robotic car to correct its position in real-time. This clearly demonstrates how system control algorithms can turn input data from external sensors into intelligent motion. Furthermore, we gained practical experience by applying the theoretical concepts into a useful and common application: distance control. This lab served as a base excercise in designing reliable and responsive control systems for real-world applications.