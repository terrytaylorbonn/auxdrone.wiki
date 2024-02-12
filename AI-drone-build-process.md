The diagram below sums up the long-term start-to-finish AI drone build process. The core focus is on the AI (object recognition), not the drone. 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/3363fb64-57b7-4f84-a6f5-43068298fb00)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/35a6d180-e7c0-4aa0-a237-24e55bf671f2)



- **[PART A Sim all](PART-A-Sim-all)** 

  - **1_sim_all** (in the above diagram) highlights all of the simulated components described [1 Sim all](1-Sim-all). *This chapter will be split up into a few chapters in the future.*

- **[PART B Sim partial](PART-B-Sim-partial)**

  - **2_AI (object_recognition)** highlights the CC (Nvidia Jetson Nano or PI4) that performs object recognition on the camera output in [2 Real AI CC + camera](2-Real-AI-CC-&-camera).

  - **3_flight_commands** encircles CC Python (Pymavlink, maybe MavSDK in future) program that sends MAVlink flight commands to the sim FC. See 
[3 Real CC flight commands -> Sim FC](3-Real-CC-flight-commands-&-sim-FC).

  - **4_flight_plan** highlights the ground control software and components use to fly the drone manually or with a flight plan (see [4 Flight plan -> Sim FC](4-Flight-plan-&-sim-FC)).

- **[PART C Real drone](PART-C-Real-drone)**

  - **5_drone_build** highlights the components of the basic drone to be built in February 2024 from a Holybro kit (see [5 Drone build](5-Drone-build)).

  - **6_autonomous** highlights AI-controlled flight for a real copter (FC). See [6 Real CC flight commands -> Real FC (autonomous flight)](6-Real-CC-flight-commands-&-real-FC). 

- **[PART D Further study](PART-D-Further-study)**

  - **7_ROS** highlights the ROS and lidar (see [7 ROS](7-ROS)). This was originally to be a part of the first goal, but I discovered that (I think) I dont need it. Will do afte the first goal reached. 

  - **8 AI algorithms** (see [8 AI algorithms](8-AI-algorithms)).