AI (object detect / recog) started out as the core focus of my ZiptieAI project (the drone was just the AI carrier). And it still is.


<!--
- AI is not artificial intelligence. Its simulated / fake intelligence.
- AI functionality (such as object detect / recog) is very valuable for small drones.
- AI has recently become viable and practical for operation on small cheap drones.
- AI is only a part of the "intelligence" of the modern quadcopter.
-->

AI on a quadcopter typically runs on the
- FC (flight controller)
- CC (companion computer)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f1d0deca-caba-46e6-a78a-cfd3303cebcf)

<!--
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/99561035-1089-49f8-804a-e73ed75e2069)
-->

What is (small cheap drone) AI? **
- Performed by FC:
  - 1 Fly by wire (similar to modern jets).
  - 2 Mission automation 
- Performed by CC:
  - 3 Object detection / recognition
  - 4 Pilot assistance (similar to driver assistance in modern cars).
  - 5 Autonomous flight (the drone can fly a pre-determined flight or modify the flight plan in response to external events)

** In reality, all of the above (including object recog and AI in general) have nothing to do with real intelligence. I use the blanket term "AI" for the sake of simplicity.

#### 1 Fly by wire (FC)

Just as in a modern fighter jet, the quadcopter pilot does not control the flight control surfaces (the 4 rotors). Instead, the pilot inputs flight commands using an RC. The flight controller (Pixhawk 6c for example) performs all of the complex flight control.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/9ae9f3e3-5cbc-40b6-a2be-3be2c25260fe)


#### 2 Mission automation

Mission software (such as QGroundControl or Mission Planner) is used to create a flight plan that is uploaded to the FC.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/234b08b3-9256-490a-8817-806cbca45873)


#### 3 Object detection / recognition

<!--
low power, low cost, low weight, simpler apis
greater performance, better algorithms
-->

The AI for this project focuses mainly on object detection and recognition. The CC (companion computer or mission computer)
  - Receives input from the camera via ROS messages (or a direct connection to the camera without ROS).
  - Runs an AI routine to detect or recognize object. 
  - Sends messages to the ground station or to the FC (to modify the flight plan).

  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e8bb1a0d-a40c-4443-85f1-3c83634354f4)

#### 4 Pilot assistance

Object detection could be used to alert a pilot of some detected object. This could be really useful when a pilot is flying in a complex environment. This is comparable to collision avoidance and driver alert in modern cars.

Modern AI algorithms running on cheap HW can sometimes do a better job of detection than humans. 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/81ea4f2e-e0b0-4bf0-93ed-605524e9bb5b)

#### 5 Autonomous drone control (by CC)

An autonomous AI drone can
- Fly the drone (continue the mission or return home) if the connection with the operator is lost.
- React to unexpected situations. For example, in the pic below, at X something occurs (maybe a special object was recognized) that causes the CC to send commmands to the FC to  
  - (1) take special action then 
  - (2) return to launch.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/d6fcb077-6611-425b-b2aa-c0e9e0672ef2)



