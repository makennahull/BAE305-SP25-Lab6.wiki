# Laboratory Report for Lab 6 of BAE305 Spring 2025
# Lab 6- Moving with Purpose: Sensing and Mobility for Basic Robot Applications
* By: Makenna Hull and Leah Moylan
* Date Submitted: March 12, 2025

# Summary
The goal of this lab was to become familiar with the ultrasonic sensor. Using an H-bridge system, we were able to operate motors. We also became familiar with the motor driver and how it is used in circuits involving motors. A larger portion of this lab revolved around the code built to operate the motors. This code was written in C++. Our code for the ultrasonic sensor with the goal of distance measuring worked, and our algorithm for the motor driver that controlled motor movement worked. When trying to combine the two codes, we were not able to get both systems to run at the same time. 

# Materials

- Computer running Arduino IDE
- RedBoard
- Ultrasonic Sensor
- Two motors
- Motor Driver

# Assembly Procedures
### Part 1 - Learn to listen
1. We built a circuit to connect the Ultrasonic Sensor to the RedBoard according to Figure 1.

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab6/blob/main/.jpg">
</p>
<p align="center">
  <em>Figure 1. RedBoard & Breadboard Schematic for Part 1 (taken from lab manual)</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab6/blob/main/Circuit one.jpg">
</p>
<p align="center">
  <em>Figure 2. Part 1 Built Circuit</em>
</p>

2. We used the HC_SR04.ino code from the Arduino project hub website. See test procedures Part 1.

3. We tested the algorithm. See test procedures Part 1.

### Part 2 - Move it
1. We changed our circuit to include two motors according to Figure 3.

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab6/blob/main/.jpg">
</p>
<p align="center">
  <em>Figure 3. RedBoard & Breadboard Schematic for Part 2 (taken from lab manual)/em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab6/blob/main/circuit two.jpg">
</p>
<p align="center">
  <em>Figure 4. Part 2 Built Circuit</em>
</p>

2. We opened and modified the code from the Sparkfun website link provided in the lab manual so that both motors were controlled and so the motors would move at a slow, medium, and fast speed depending on serial port input. See test procedures Part 2. 

3. We tested the movement of the motors by making them turn right, left, and backward at slow, medium, and fast speeds.

4. We changed the code so that the motors stop when the Ultrasonic Sensor measures the distance to the obstacle to be less than 10cm.

# Test Equipment
1. Ruler
2. Portable Charger or other obstacle to place in front of Ultrasonic Sensor

# Test Procedures
### Part 1
```c++
// define pins that trig and echo are connected to
const int trigPin = 11;  
const int echoPin = 12; 

// duration defines length of sound wave, distance defines how far away the object is
float duration, distance; 

void setup() {
  // put your setup code here, to run once:   

  // set trig to output, set echo to input, start serial communications
  pinMode(trigPin, OUTPUT);  
  pinMode(echoPin, INPUT);  
  Serial.begin(9600); 

}

void loop() {
  // put your main code here, to run repeatedly:
  // make sure pin is in low first
  digitalWrite(trigPin, LOW);  
  delayMicroseconds(2);  

  // send out 8 cycle sonic burst from transmitter
  digitalWrite(trigPin, HIGH);  
  delayMicroseconds(10);  
  digitalWrite(trigPin, LOW);  

  duration = pulseIn(echoPin, HIGH); 

  distance = (duration*.0343)/2;   

  Serial.print("Distance: ");  
  Serial.println(distance);  
  delay(100);  
}
```
1. We placed our circuit in front of a portable charger with the Ultrasonic Sensor facing it. 
2. We opened the serial monitor in Arduino IDE to view the distance output from the Ultrasonic Sensor.
3. We moved the circuit closer and farther from the charger to make sure the Sensor was tracking changes in distance.
4. We placed a ruler flat on the table with 0cm at the start of the Ultrasonic Sensor. We moved the charger by 1 mm and recorded how precise the Sensor recorded the change in distance as.

### Part 2
```C++
// Motor A (Right Motor) Pins
const int AIN1 = 13;
const int AIN2 = 12;
const int PWMA = 11;

// Motor B (Left Motor) Pins
const int PWMB = 10;
const int BIN2 = 9;
const int BIN1 = 8;

const int driveTime = 30;  // Time (ms) per inch
const int turnTime = 30;    // Time (ms) per degree

const int trigPin = 7;  
const int echoPin = 6; 
float duration, distance; 

String botDirection;  // Stores direction command
String speedLevel;    // Stores speed level (slow, medium, fast)
int speedValue;       // Stores corresponding speed value

/********************************************************************************/
void setup() {
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  pinMode(trigPin, OUTPUT);  
  pinMode(echoPin, INPUT);  

  Serial.begin(9600);
  Serial.println("Enter a direction and speed.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Speed options: slow, medium, fast");
  Serial.println("Example: f slow");
}

/********************************************************************************/
void loop() {

  if (true) {  // If switch is ON
    if (Serial.available() > 0) {
      botDirection = Serial.readStringUntil(' ');  // Read direction command
      speedLevel = Serial.readStringUntil('\n');  // Read speed level

      // Convert speed level to corresponding speed value
      if (speedLevel == "slow") {
        speedValue = 50;
        Serial.println("Speed is slow");
      } else if (speedLevel == "medium") {
        speedValue = 150;
      } else if (speedLevel == "fast") {
        speedValue = 250;
      } else {
        Serial.println("Invalid speed. Use 'slow', 'medium', or 'fast'.");
        return;  // Exit the loop and wait for a valid input
      }

      Serial.print("Direction: ");
      Serial.print(botDirection);
      delay(2000);
      Serial.print(" | Speed: ");
      Serial.println(speedLevel);

      if (botDirection == "f") {  // Forward
        rightMotor(speedValue);
        leftMotor(speedValue);
       // delay(driveTime * 10);
       
      } 
      else if (botDirection == "b") {  // Backward
        rightMotor(speedValue);
        leftMotor(speedValue);
        //delay(driveTime * 10);
        
      } 
      else if (botDirection == "r") {  // Turn Right
        rightMotor(-speedValue);
        leftMotor(speedValue);
        //delay(turnTime * 90);
        
      } 
      else if (botDirection == "l") {  // Turn Left
        rightMotor(-speedValue);
        leftMotor(speedValue);
        //delay(turnTime * 90);
       
      }
    }
  }
  
  sensor();
}

void sensor() {
   // make sure pin is in low first
  digitalWrite(trigPin, LOW);  
  delayMicroseconds(10);  
  // send out 8 cycle sonic burst from transmitter
  digitalWrite(trigPin, HIGH);  
  delayMicroseconds(10);  
  digitalWrite(trigPin, LOW);  

  duration = pulseIn(echoPin, HIGH); 

  distance = (duration*.0343)/2;   

  Serial.print("Distance: ");  
  Serial.println(distance);  

  if (distance < 10)
  {
     rightMotor(0);
     leftMotor(0);
  }  
  delay(2);

}
/********************************************************************************/
void rightMotor(int speed) {
  if (speed > 0) {  // Forward
    digitalWrite(AIN1, HIGH);
    digitalWrite(AIN2, LOW);
  } else if (speed < 0) {  // Backward
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, HIGH);
    speed = -speed;  // Convert to positive for PWM
  } else {  // Stop
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, LOW);
  }
  analogWrite(PWMA, speed);
}

/********************************************************************************/
void leftMotor(int speed) {
  if (speed > 0) {  // Forward
    digitalWrite(BIN1, HIGH);
    digitalWrite(BIN2, LOW);
  } else if (speed < 0) {  // Backward
    digitalWrite(BIN1, LOW);
    digitalWrite(BIN2, HIGH);
    speed = -speed;  // Convert to positive for PWM
  } else {  // Stop
    digitalWrite(BIN1, LOW);
    digitalWrite(BIN2, LOW);
  }
  analogWrite(PWMB, speed);
}
```
1. We tested the code by inputting each combination of "f," "l," "b," "r" and "slow," "medium," "fast" into the serial port when prompted.

# Test Results
### Part 1
Code Sections:
- Initial variables: Initialize the pin that trig and echo are connected to. Define the float variables duration and distance which store the length of the sound wave and how far away the object is.
- Setup: Set trig to output, echo to input, and begin serial communications.
- Loop: Trig sends out a sonic burst that bounces off the obstacle and is received back into the echo pin. Prints how far away the obstacle is in the serial monitor.
Changes Made:
 - None
Execution:
- The code worked as intended

### Part 2
Code Sections:
- Initialize Variables: Set the left and right motor pins and trig and echo pins. Set the drive time and turn Time. Define float variables duration and distance. Initialize speed value and bot direction.
- Setup: Set all pins but echo to output, set echo to input. Begin serial communications and prompt the user for a direction and a speed in the serial port.
- Loop: Receives user input for direction and speed and turns on motors in appropriate directions and speeds using if else statements.
- Sensor: Trig sends out a sonic burst that bounces off the obstacle and is received back into the echo pin. Prints how far away the obstacle is in the serial monitor. If distance is less than 10cm, stops the left and the right motor.
- rightMotor: Determines speed for the right motor.
- leftMotor: Determines speed for the left motor.
Changes Made:
 - 
Execution:
- Before we introduced the sensor stopping the motors if the obstacle was less than 10cm away, everything worked as intended. We demonstrated this to Dr. Jarro in class. The motors would spin in the correct direction and speed based on user inputs. Once we added the code for the sensor, we could not get the motors to spin again. Dr. Jarro looked at our circuit and code and could not figure out why.

# Discussion

For the sensing system, we were concerned with finding the resolution and precision of the algorithm. Resolution is the minimum distance you can measure with enough precision and accuracy. Since we used a provided ruler to test our algorithm, the resolution is to the hundredths of a centimeter. To determine the precision of our system, we set the obstacle, and the reading was 21.16 (cm). After moving the obstacle forward 1mm, the ending reading was 20.85. You would expect the ending value to be 21.06, but our difference increased by an extra 0.21. This 0.21 value shows that our system does not have high precision. If it did, a difference of 1mm would have been measured. I would categorize the precision of the sensing system as moderate. Our system noticed the change in distance, just not as consistently as possible.  

Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?
Think about the lab exercises and make any interesting observation or analysis in this section too. Show that you learned something in this lab.


# Conclusion

In summary, we set up an H-bridge system to run electric motors using a code in C++ and the Arduino IDE system. We also utilized an ultrasonic sensor to set up a "distance to an object" algorithm. Both the sensor and motor systems worked separately, but we were unable to get them integrated and working together correctly. We also had our circuit set up incorrectly, which resulted in frying an ultrasonic sensor. To set the circuit up, we based it on the figure from the lab manual. What needs switched on your circuit when added the motor bridge could be more clear for future groups, so they do not run into this issue as well. 

