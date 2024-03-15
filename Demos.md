The following are a few demos/samples for of some of the things I got running. 

8 **HITL sim works on new Pixhawk 6c with Jetson Nano object recognition (920s camera).** 24.0315. See [3.1_hitl1_px4_nano+camera+objrecog_v16_24.0315.docx](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t). My long term goal is an intelligent AI drone. The drone follows a flight plan or is flown manually. The drone has a companion computer (Nano) and camera. When the drone recognizes an object, it takes specific (maybe asking the operator first, as in this demo). 

This demo is close to that goal. It misses that goal in the following ways
- It has a real FC (flight controller), but the world and the copter frame/motors are simulated (jmavsim).
- The connection Nano <> FC (the nano sends flight commands to the FC in response to recognized object) is via wifi/router/eth-cable/qgc 
   
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/dd73c307-58d6-4c4a-b383-e411b4af5d95) 


![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/1ca7a0f1-206c-48b5-8f8b-ab5bf4798213)



7 **HITL sim works on new Pixhawk 6c.** 24.0306. See [3.1_hitl1_px4_v06_24.0306.docx](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t).
   
6 **[X2 Total sim PX4 Matlab UAV toolbox](Total-sim-PX4-Matlab-UAV)** 24.0222. My test on Windows (the Microsoft sim on right only works in windows; half of the examples are Win11, other half Ubuntu 20.04). Various bugs, a bit chaotic.
   
5 **[X1 Core simulation](Total-sim-PX4-core) (24.0219).** PX4 is impressive. I was able to get the basics (simulation, flight waypoints) up and running within a day. When I started exploring drones, all that I read said that Ardupilot was easier to use than PX4. Wrong. Granted, I learned a lot of basics during the 2 months I spent with Ardupilot, but my initial impression is that PX4 is much better of a choice. I still need to work with PX4 more.

4 **[Part 1 (A) Total simulation](Part-1-Total-simulation) (Feb 2024).** I got my start with drones by doing a big [start-to-finish youtube series from Intelligent Quads](https://www.youtube.com/playlist?list=PLy9nLDKxDN683GqAiJ4IVLquYBod_2oA6) in Dec 2023 (was the only start-to-finish step-by-step demo I could find). I went through the whole series again Feb 9-12, 2024. There are 4 docx files, for details see wiki pages [P1 core](Total-sim-P1-core), 
[P2 ROS node mission](Total-sim-P2-ROS), [AP3a AI Yolo object recognition](Total-sim-P3a-AI-Yolo), [AP3b Lidar object avoidance](Total-sim-P3b-Lidar), [P4 swarms](Total-sim-P4-swarms).

3 **[Partial sim + real CC/cam (no Gaz) (B1.2_ubuntu_haar_pymavlink_v26_24.0213.docx)](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ) (Jan 2024).** I repeated the first half of the original demo, but this time used a real companion computer (CC) and camera. I used Haarcascades for object recognition (AI). Search for chapter "24.0131-3 Run mission".

2 **[Partial sim + real CC/cam + Gaz (B1.2_ubuntu_haar_pymavlink_v26_24.0213.docx)](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ) (Feb 2024).** I repeated the simulation with the CC/camera but this time added Gazebo (world sim tool).  Search for section "4 Load and run mission (CC/AI_script control) (MP not required)".

1 **[Gesture control (B1.3_ubuntu_mediapipe_pymavlink_.docx)](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ) (6 Feb 2024).** Uses mediapipe AI to recognize hand gestures (open, closed right hand) to control the simulated copter flight. In this example holding up an open right hand (in front of usb camera) causes the sim copter to pause the mission (the CC could then take over control). A close right hand (fist) continues the mission. 

