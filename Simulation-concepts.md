The [Gdrive](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm) document **_concepts.docx** (draft) explains the concepts for the AI drone project in more technical detail. 

This diagram shows all the components of the simulated drone.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/9c86f471-ad64-4f0b-8a17-fb764e2c0663)

### 1 Total simulation

You can simulate all components. A sim camera on a sim copter recognizes a sim person and tells the copter to land near the person (search and rescue). All this in a sim world.

### 2 Partial simulation

testing the AI requires real camera and and CC. 
  1 A real PI camera sends video to the real Nano.
  2 The real Nano (or PI4) performs object recognition.
  3 The sim drone (SITL running on Ubuntu PC) sends sim sensor data (UDP) to the mission software program (on the Nano). 
  4 The mission program running on the Nano sends flight control commands (TCP) to the sim drone. 
basically you test your AI autonomous program safely on sim drone.

### 3 World simulation

Sim world (Gazebo, in blue boxes).

Following shows a sim world with sim person and camera. 

### 4 FC simulation

Sim FC (SITL) running Ardupilot firmware.

What makes FC simulation so effective is that the FC (1) controls the control surfaces to control flight, (2) runs typically on very tested and standardized software versions, (3) receives text messages that specify the required end result (where to go, how high, fast, takeoff/land, etc), (4) knows where it is (via INS, GPS, etc). Couple that with a good simulated environment with good physics package and the result is realistic (performance; realistic visuals are not that great). Thus you can test accurately (a) manual flight or (b) flight plans. Before first flight. Very valuable.  

### 5 CC simulation

Sim CC (companion computer).

### 6 GCS 

(ground control software that runs on PC) that creates the flight plan that is uploaded to the FC (the copter follows this flight plan unless instructed (for example, by the CC) to do otherwise. Also could include RC.

### 7 Communication tools 

such as ROS, MavROS (Mavlink protocol to ROS), Pymavlink (Python library for Mavlink), and MavProxy.

