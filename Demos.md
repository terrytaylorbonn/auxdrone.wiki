The following are a few demos/samples for of some of the things I got running. 

8 **HITL sim works on new Pixhawk 6c with connection to NANO.** 24.0313. See [3.1_hitl1_px4_NEW_v13_24.0313.docx](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t). I hacked around for a while and found how to connect the NANO to the Pixhawk 6C **via wifi** while running a JSim simulation. A pymavlink program on the Nano commanded the 6c to land, and it did (in the simulator). :)  Yellow diagram is from https://docs.px4.io/main/en/simulation/hitl.html (generalized, unclear), in white is my specific example that worked. I should get what I need from Amazon today to connected the Nano directly (by wire) to the 6c (which is how you want it to connect on the real copter), but this demo shows that with any connection the pymavlink works in HITL. Details are everything, stepbystep, which PX4 docs dont provide. I do. :) (note: QGC runs on ubuntu.. need to add to diagram)
   
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/1e4229d9-8ca1-4a78-bfaf-bb5a06b17ce9)


7 **HITL sim works on new Pixhawk 6c.** 24.0306. See [3.1_hitl1_px4_v06_24.0306.docx](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t).
   
6 **[X2 Total sim PX4 Matlab UAV toolbox](Total-sim-PX4-Matlab-UAV)** 24.0222. My test on Windows (the Microsoft sim on right only works in windows; half of the examples are Win11, other half Ubuntu 20.04). Various bugs, a bit chaotic.
   
5 **[X1 Core simulation](Total-sim-PX4-core) (24.0219).** PX4 is impressive. I was able to get the basics (simulation, flight waypoints) up and running within a day. When I started exploring drones, all that I read said that Ardupilot was easier to use than PX4. Wrong. Granted, I learned a lot of basics during the 2 months I spent with Ardupilot, but my initial impression is that PX4 is much better of a choice. I still need to work with PX4 more.

4 **[Part 1 (A) Total simulation](Part-1-Total-simulation) (Feb 2024).** I got my start with drones by doing a big [start-to-finish youtube series from Intelligent Quads](https://www.youtube.com/playlist?list=PLy9nLDKxDN683GqAiJ4IVLquYBod_2oA6) in Dec 2023 (was the only start-to-finish step-by-step demo I could find). I went through the whole series again Feb 9-12, 2024. There are 4 docx files, for details see wiki pages [P1 core](Total-sim-P1-core), 
[P2 ROS node mission](Total-sim-P2-ROS), [AP3a AI Yolo object recognition](Total-sim-P3a-AI-Yolo), [AP3b Lidar object avoidance](Total-sim-P3b-Lidar), [P4 swarms](Total-sim-P4-swarms).

3 **[Partial sim + real CC/cam (no Gaz) (B1.2_ubuntu_haar_pymavlink_v26_24.0213.docx)](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ) (Jan 2024).** I repeated the first half of the original demo, but this time used a real companion computer (CC) and camera. I used Haarcascades for object recognition (AI). Search for chapter "24.0131-3 Run mission".

2 **[Partial sim + real CC/cam + Gaz (B1.2_ubuntu_haar_pymavlink_v26_24.0213.docx)](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ) (Feb 2024).** I repeated the simulation with the CC/camera but this time added Gazebo (world sim tool).  Search for section "4 Load and run mission (CC/AI_script control) (MP not required)".

1 **[Gesture control (B1.3_ubuntu_mediapipe_pymavlink_.docx)](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ) (6 Feb 2024).** Uses mediapipe AI to recognize hand gestures (open, closed right hand) to control the simulated copter flight. In this example holding up an open right hand (in front of usb camera) causes the sim copter to pause the mission (the CC could then take over control). A close right hand (fist) continues the mission. 

