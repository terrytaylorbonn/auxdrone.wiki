The Gdrive (https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm) document 0_sim_concepts_.docx (draft) explains the major AI and drone concepts. The content and organization are my own.

This document is currently low priority. I will be better able to create the conceptual documentation after I have finished building and testing a drone. The only reason created this document was because I could find no such document in the internet that provided a good presentation of the subject.

The diagram below (which needs to be updated) sums up the drone build process.

- 1_drone_sim highlights all of the simulated components described in document #1 (chapter 1 of this site).
- 2_object_recognition (AI) highlights the camera and CC (companion computer, Nvidia Jetson Nano or PI4) that perform object recognition in document #2 (chapter 2 of this site).
- I need to update this diagram to include AI controlled simulation in document #3 and flight plan controlled simulation in document #4 (chapters 3 and 4 of this site).
- 3_drone_build highlights the components of the basic drone to be built in February 2024 from a Holybro kit ("DRONE + GC" below the dashed line shows the drone and ground control components of the basic non-AI drone to be built). This process will be described in document #5 (chapter 5 of this site).
- 4_drone_flight highlights the ground control software and components use to fly the drone manually or with a flight plan. To be described in document #4 (chapter 4 of this site).
- 5_autonomous highlights the Pymavlink (Python) program that runs on the CC and sends flight commands to the FC based on AI outputs (autonomous flight). This process will be described in document #5 (chapter 5 of this site).
- Document #6 AI-controlled flight is not shown in the diagram. The (outdated) diagram shows 6_ROS. I recently discovered that I could build the autonomous drone without using the complex ROS installation.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5cf20159-ae30-446a-8386-8cd62dde2749)

A conceptual diagram of my drone from the simulation concepts document