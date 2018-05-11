This page described the requirements of the project. (Work still in progress) 

# 1. Purpose of the project
## Problem Statement
Extension of the railway model in Zusebau room 2045 by a Crossing Gate. 
## Introduction
This document describes the requirements, functionalities and goals of the Railway Crossing Gate
## Goals 
This project designs a railway crossing gate which will be operated by a servo motor. A train is detected by sensors before and after the crossing. The gate is open when no train is in the area and closed as soon as a train is on or near the crossing. 

# 2. Users of the product
This project is made as a simplified example of the railway barrier system. Upon modification governments and private railway corporations can use this product.

# 3. Constraints 
-	The servomotors are controlled only by a microcontroller.
-	The railway model in Zusebau room 2045 used. 
-	No modification will be done to the model.
-	The microcontroller is restricted to Arduino 3.3. 
-	The system is designed for 2 – way railway.
-	Nothing but the train should be present on the railway at all times.


# 4. Facts and assumptions 
Facts: The servomotor which operates the opening and closing of the gate is controlled by the microcontroller. The barrier needs some time to open the gate.
Assumption: The ultrasonic sensors work upon detection of a train. 

# 5. Scope of the work
Hardware component: The hardware part is the design of a circuit which controls movement of the servomotor based on train detection by the ultrasonic sensors. This forms the physical unit of the project.
Software component: The software component is the writing of code in arduino IDE to control the microcontroller. 

# 6. Functional requirements
## Train detection
Rationale: The sensors detect an incoming train and accordingly send signal to the microcontroller. 

Fit Criterion: The train is detected once it is within a defined distance range. The train cannot be detected before it comes within the sensors range. 
## Gate closing 
Rationale: The servomotor should be turned to close the gate once a train is detected and stays open while the train is passing. 

Fit Criterion: The gate does not close until a train is detected. Under no circumstances will the gate open while the train is passing.
## Gate opening 
Rationale: The servomotor should be turned to open the gate once the train has passed and stays open until a train is detected.

Fit Criterion: The gate does not open until a train has passed. Under no circumstances will the gate open while the train is passing.

# 7. Operational requirements
The finalized requirements are as follows:
- The system should work automatically.
- The system should work in any reasonable environment.
- The sensors should detect an incoming train from a reasonable distance.
- Upon the detection of an incoming train, the microcontroller should turn the servomotor to close the gate. 
- Under no circumstances will the gate open while the train is passing.
- Upon departure of the train, the gates will be open again.

# 8. Tasks
## Hardware task 
The hardware task consists of setting up two pair of sensors, one for detecting the coming of a train and the other for detecting the departure of the train. The two sensors of each pair are separated from each other by a distance at most the length of the train. 
Two servomotors to each of which a plastic bar is attached form the gate. The sensors and the servomotors are connected to the microcontroller. The whole circuit connection is powered by a battery and mounted on a breadboard.
## Software task
The software task is writing the code to control the operation of the microcontroller in the Arduino IDE. 

# 9. Required items
-	PC (1)
-	Breadboard (1)
-	Arduino microcontroller (1)
-	Ultrasonic sensors (4)
-	Servomotors (2)
-	Plastic bar (2)
-	Buzzer (2)
-	LED (2)
-	Jumper cables and connectors