# Laboratory Report for Lab 6 of BAE305 Spring 2025
# Lab 6- Moving with Purpose: Sensing and Mobility for Basic Robot Applications
* By: Makenna Hull and Leah Moylan
* Date Submitted: March __, 2025

# Summary
Lab goal; summary of work performed; summary of outcome
The goal of this lab was to become familiar with the ultrasonic sensor. Using an H-bridge system, we were able to operate motors. Also also became familiar with a motor driver.

# Materials
List materials used in the lab (not the testing equipment, but that used to build the lab project)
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
1. Fluke 87 V DMM
2. Oscilloscope Tektronix TS2012
3. Function Generator
4. Power Supply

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
The results obtained for step 1.1 of this lab are shown in the table below.
**Table 1: Resistor Values Table**
|Expected Value (&Omega;)|Measured Value (&Omega;)|Within Tolerance|
|----------|----------|----------|
|4.7M|4.69M|Yes|
|15|15.1|Yes|
|180|180.3|Yes|
|8200|8220|Yes|

2. The results obtained for step 1.2 of this lab are shown in the table below.
**Table 2: Capacitor Values Table**
|Expected Value (&mu;F)|Measured Value (&mu;F)|Within Tolerance|
|----------|----------|----------|
|470|400|Yes|
|1|1.08|Yes|
|0.000022|0.00039|No|
|0.001|0.00145|Yes|

# Discussion

Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?
Think about the lab exercises and make any interesting observation or analysis in this section too. Show that you learned something in this lab.


# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).
In summary, we measured the resistance using the DMM we found out that most of the resistors fell within the tolerance.
We also used a sensor and an Arduino controller to read a physical value. The error was acceptable/ too large. I think the resistance and capacitance measurements were long and repetitive, a better use of this time would have been to use the mathematical options of the oscilloscope.


