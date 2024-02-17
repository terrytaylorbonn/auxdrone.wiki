The [Gdrive](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm) document **_concepts.docx** (draft) explains the concepts for the AI drone project in more technical detail. 

This pages discusses
- 1 Simulation components
- 2 World simulation
- 3 FC simulation
- 4 Total simulation
- 5 Partial simulation

### 1 Simulation components

This diagram shows all the components of the simulated drone.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/9c86f471-ad64-4f0b-8a17-fb764e2c0663)

The components above include:
- Sim world (Gazebo, in blue boxes).   
- Sim FC (SITL) running Ardupilot firmware.  
- Sim CC (companion computer).
- Communication tools such as ROS, MavROS (Mavlink protocol to ROS), Pymavlink (Python library for Mavlink), and MavProxy.
- GCS (ground control software that runs on PC) that creates the flight plan that is uploaded to the FC (the copter follows this flight plan unless instructed (for example, by the CC) to do otherwise. Also could include RC.


### 2 World simulation

Following shows a sim world with sim person and camera. 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/614442e2-64d1-46b3-822a-e2a28c1041ac)

### 3 FC simulation

What makes FC simulation so effective is that the FC (1) controls the control surfaces to control flight, (2) runs typically on very tested and standardized software versions, (3) receives text messages that specify the required end result (where to go, how high, fast, takeoff/land, etc), (4) knows where it is (via INS, GPS, etc). Couple that with a good simulated environment with good physics package and the result is realistic (performance; realistic visuals are not that great). Thus you can test accurately (a) manual flight or (b) flight plans. Before first flight. Very valuable.  

### 4 Total simulation

You can simulate all components. A sim camera on a sim copter recognizes a sim person and tells the copter to land near the person (search and rescue). All this in a sim world.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/614442e2-64d1-46b3-822a-e2a28c1041ac)

### 5 Partial simulation

But sim all has a big shortcoming. The sim camera and the sim CC that does the sim object recognition are probably not accurate representations of the actual CC (below left shows my Nano) and camera (PI camera below right).

The solution is “partial” simulation shown in the diagram below:
  1 A real PI camera sends video to the real Nano.
  2 The real Nano (or PI4) performs object recognition.
  3 The sim drone (SITL running on Ubuntu PC) sends sim sensor data (UDP) to the mission software program (on the Nano). 
  4 The mission program running on the Nano sends flight control commands (TCP) to the sim drone.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/782d0ced-59a9-491b-8e22-466ecb2b3fb1)


