(this page is outdated)

The Gdrive document 0_sim_concepts_.docx (draft) explains the concepts (as I understand them) for my AI drone project. This document is currently low priority. I will be better able to create the conceptual documentation after I have finished building and testing a drone. The only reason I created this document was because I could find no such document in the internet that provided a good presentation of the subject, and I needed something.

The diagram below sums up the AI drone build process.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/3363fb64-57b7-4f84-a6f5-43068298fb00)

- **1_sim_all** highlights all of the simulated components described [1 Sim all](1-Sim-all). Note: The diagram included 7_ROS (the Lidar, ROS nodes, and MAVROS) that are not part of the first end goal.

- 2_object_recognition (AI) highlights the camera and CC (companion computer, Nvidia Jetson Nano or PI4) that perform object recognition in document #2 (chapter 2 of this site).

- I need to update this diagram to include AI controlled simulation in document #3 and flight plan controlled simulation in document #4 (chapters 3 and 4 of this site).
- 3_drone_build highlights the components of the basic drone to be built in February 2024 from a Holybro kit ("DRONE + GC" below the dashed line shows the drone and ground control components of the basic non-AI drone to be built). This process will be described in document #5 (chapter 5 of this site).
- 4_drone_flight highlights the ground control software and components use to fly the drone manually or with a flight plan. To be described in document #4 (chapter 4 of this site).
- 5_autonomous highlights the Pymavlink (Python) program that runs on the CC and sends flight commands to the FC based on AI outputs (autonomous flight). This process will be described in document #5 (chapter 5 of this site).
- Document #6 AI-controlled flight is not shown in the diagram. The (outdated) diagram shows 6_ROS. I recently discovered that I could build the autonomous drone without using the complex ROS installation.

