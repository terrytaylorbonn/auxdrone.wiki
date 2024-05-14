started out as AI with core, ziptie drone is jsut the carrier.
and still is the plan.

#### 1 Autonomous, "intelligent"

AI is becoming easy to use (dont have to be a genius to set it up). An AI drone is autonomous. Lost the connection with the operator? No problem, continue the mission. Lost GPS? No problem, use a different method to navigate. Low power (the battery can handle the extra load). The image below shows FPV (first person view) mission copters. Note the zip ties (fast, flexible, mission orientied).


#### low power, low cost, low weight, simpler apis

#### greater performance, better algorithms

#### 2 Object detection / recognition

#### 2 Object detection / recognition


The AI for this project focuses mainly on object detection and recognition. The CC (companion computer or mission computer)
  - Receives input from the camera via ROS messages (or a direct connection to the camera without ROS).
  - Runs an AI routine to detect or recognize object. 
  - Sends messages to the ground station or to the FC (to modify the flight plan)

  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e8bb1a0d-a40c-4443-85f1-3c83634354f4)

The following diagrams shows where the CC fits in the drone physically and functionally ("flight board" = CC). The second diagram is from Intelligent Quads.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a1ab00d8-4f72-4445-a64d-fbaf6f3c64f9)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7d3169c1-1ccb-40cc-9591-5681fd45652c)