(this page is outdated)

The Gdrive document 0_sim_concepts_.docx (draft) explains the concepts (as I understand them) for my AI drone project. This document is currently low priority. I will be better able to create the conceptual documentation after I have finished building and testing a drone. The only reason I created this document was because I could find no such document in the internet that provided a good presentation of the subject, and I needed something.

The diagram below sums up the AI drone build process.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/3363fb64-57b7-4f84-a6f5-43068298fb00)

- **1_sim_all** highlights all of the simulated components described [1 Sim all](1-Sim-all). Note: The diagram includes 7_ROS (Lidar, ROS nodes, and MAVROS) that are not part of the first end goal.

- **2_AI (object_recognition)** highlights the CC (Nvidia Jetson Nano or PI4) that performs object recognition on the camera output in [2 Real AI CC + camera](2-Real-AI-CC-Sim-FC).

- **3_flight_commands** encircles CC Python (Pymavlink) program that send MAVlink flight commands to the sim FC. See 
[3 Real CC flight commands -> Sim FC](3-Real-CC-flight-commands-Sim-FC).

- 4_flight_plan highlights the ground control software and components use to fly the drone manually or with a flight plan. To be described in document #4 (chapter 4 of this site).


- 5_drone_build highlights the components of the basic drone to be built in February 2024 from a Holybro kit ("DRONE + GC" below the dashed line shows the drone and ground control components of the basic non-AI drone to be built). This process will be described in document #5 (chapter 5 of this site).

- **6_autonomous** highlights AI-controlled flight for a real copter (FC). See [6 Real CC flight commands -> Real FC (autonomous flight)](6-Real-CC-flight-commands-Real-FC). 

- **7_ROS** highlights the ROS and lidar (see [7 ROS](7-ROS)). This was originally to be a part of the first goal, but I discovered that (I think) I dont need it. Will do afte the first goal reached. 
