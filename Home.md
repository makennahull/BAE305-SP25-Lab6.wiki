# Laboratory Report for Lab 6 of BAE305 Spring 2025
# Lab 6- Moving with Purpose: Sensing and Mobility for Basic Robot Applications
* By: Makenna Hull and Leah Moylan
* Date Submitted: March 12, 2025

# Summary
The goal of this lab was to become familiar with the ultrasonic sensor. Using an H-bridge system, we were able to operate motors. We also became familiar with the motor driver and how it is used in circuits involving motors. A larger portion of this lab revolved around the code built to operate the motors. This code was written in C++. Our code for the ultrasonic sensor with the goal of distance measuring worked, and our algorithm for the motor driver that controlled motor movement worked. When trying to combine the two codes, we were not able to get both systems to run at the same time. 

# Materials

- Computer running Arduino IDE
-RedBoard
- Ultrasonic Sensor
- Two motors
- Motor Driver

# Assembly Procedures
Provide basic summary of steps performed in lab (**Do not copy and paste from lab assignment.**) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.
1. What *YOU* did. How *YOU* did it.
2. We solder the resistors to a solder bread board.
- We set the temperature of the soldering iron to 700 &deg;C.
- We tinned the soldering iron.
- We made contact of the soldering iron, the component to be soldered, and some solder. Below is a picture.
![A test image](https://github.com/cjarro-uky/BAE305-SP24-Lab1/blob/main/20240110_100436.jpg)
Or perhaps a nicer smaller, centered image like this (using html):
<p align="center">
  <img src=https://github.com/cjarro-uky/BAE305-SP24-Lab1/blob/main/20240110_100436.jpg width=50%>
</p>

# Test Equipment
1. Ruler

# Test Procedures
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.
* To measure the equivalent resistance we placed the DMM in terminal X of R1 and terminal X on R3.
* To measure the capacitance of the capacitor we used the DMM in mode X.
If your lab requires code then this sections should be the one that describes the code. Like this:
```c++
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;

    while (mySerial.available() > 0 && newData == false) {
        rc = mySerial.read();
        if (rc != endMarker) {
            receivedChars[ndx] = rc;
            ndx++;
            if (ndx >= numChars) {
                ndx = numChars - 1;
            }
        }
        else {
            receivedChars[ndx] = '\0'; // terminate the string
            ndx = 0;
            newData = true;
        }
    }
}
```

# Test Results

# Discussion

For the sensing system, we were concerned with finding the resolution and precision of the algorithm. Resolution is the minimum distance you can measure with enough precision and accuracy. Since we used a provided ruler to test our algorithm, the resolution is to the hundredths of a centimeter. To determine the precision of our system, we set the obstacle and the reading was 21.16. After moving the obstacle forward 1mm, the ending reading was 20.85. 

Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?
Think about the lab exercises and make any interesting observation or analysis in this section too. Show that you learned something in this lab.


# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).
In summary, 

