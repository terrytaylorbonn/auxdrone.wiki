(this page still draft 24.0514)

AI (object detect / recog) started out as the core focus of my ZiptieAI project (the drone was just the AI carrier). And it still is.


What is (small cheap drone) AI? 
- AI is not artificial intelligence. Its simulated / fake intelligence.
- AI functionality (such as object detect / recog) is very valuable for small drones.
- AI has recently become viable and practical for operation on small cheap drones.
- AI is only a part of the "intelligence" of the modern quadcopter.

For ZiptieAI drones, there are 5 apspects: 

#### 1 Fly by wire (FC)

Just as in a modern fighter jet, the quadcopter pilot does not control the flight control surfaces (the 4 rotors). Instead, the pilot inputs flight commands using an RC. The flight controller (Pixhawk 6c for example) performs all of the complex flight control.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/9ae9f3e3-5cbc-40b6-a2be-3be2c25260fe)


#### 2 Missions, automation

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/234b08b3-9256-490a-8817-806cbca45873)


#### 3 Object detection / recognition (real AI)

low power, low cost, low weight, simpler apis

greater performance, better algorithms


The AI for this project focuses mainly on object detection and recognition. The CC (companion computer or mission computer)
  - Receives input from the camera via ROS messages (or a direct connection to the camera without ROS).
  - Runs an AI routine to detect or recognize object. 
  - Sends messages to the ground station or to the FC (to modify the flight plan)

  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e8bb1a0d-a40c-4443-85f1-3c83634354f4)

The following diagrams shows where the CC fits in the drone physically and functionally ("flight board" = CC). The second diagram is from Intelligent Quads.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a1ab00d8-4f72-4445-a64d-fbaf6f3c64f9)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7d3169c1-1ccb-40cc-9591-5681fd45652c)

#### 4 Pilot assistance

Object detection could be used to alert a pilot of some detected object. This could be really useful when a pilot is flying in a complex environment. this is comparable to collision avoidance and driver alert in modern cars.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/81ea4f2e-e0b0-4bf0-93ed-605524e9bb5b)

AI algorithms can now sometimes do a better job of detection than humans. 

#### 5 Autonomous drone (not "intelligent")







AI is becoming easy to use (dont have to be a genius to set it up). An AI drone is autonomous. Lost the connection with the operator? No problem, continue the mission. Lost GPS? No problem, use a different method to navigate. Low power (the battery can handle the extra load). The image below shows FPV (first person view) mission copters. Note the zip ties (fast, flexible, mission orientied).

---------------------

What is an "intelligent" AI drone?
- AI (companion computer) is the core. 
  - Object detect / recognition.
  - Flight plan.
- The drone (frame, motors, flight controller) is jsut the carrier.




