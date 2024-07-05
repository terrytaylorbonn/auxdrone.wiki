


24.0705 (0625)

CC AI (+ Mavlink) (Pix6c/PX4) (2) ([Gdrive](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ)). 
  - Create the 
    - AI program (that performs, for example, object recognition) and the 
    - C++/Python program (that, based on AI program outputs, sends flight commands (mavlink) to the FC). 
  - Flight test in the
    - (1) simulated world (HITL, part (9)), ensuring that the Mavlink commands are safe, and then the  
    - (2) real world (field test).
      - ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7b9ac11a-d7ec-4c73-8dcf-80cbe4093ba7)

<!-- 
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4031da38-3964-41c0-856b-8877a8fab203)
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/53cbc096-667c-4c01-87fc-f63844aaa253) -->


<!-- 24.0625   
In this part 2 ([Gdrive](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ)) a real CC (companion computer, PI4/Nano) is used (all other components and the world are simulated).    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b7b8865c-92ee-4ae4-8be0-63aa5f9a60db) ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/93641216-7793-4312-9f9d-6696520f056c) 
The goals for the tests in this section include
- (1) Fly sim copter (with sim FC),
- (2) stand in front of the (real) camera,
- (3) the (real) CC recognizes that I am human OR recognizes a guesture and
- (4) in response the (real) CC sends a MAVlink flight command to the sim FC (in this example to land the copter).
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/2025baa1-741f-4299-a0f3-5994403f855b) -->

<!--
I tried quite a few object recognition AI routines on Ubuntu (PI4/Nano both use a modified version of 18.04). My main concern at this time (24.0312) is to have just some kind of object recognition AI running on the PI4/Nano (not in a browser or in a notebook) so that I can test it on 
- [Part 3 Real FC (HITL)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-3-Real-FC-HITL)
- [Part 4 (C) Flight ready platform](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-4-Flight-ready-platform)
-->

The first 4 sections of this Part B ([Gdrive folder](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ)) describe how I got a few AI routines (I tried quite a few the first time around) running on the following platform HW:
- [13.1 AI Ubuntu](13.1-AI-CC-Ubuntu). Haarcascades and mediapipe gestures running on the Ubuntu (documents 2_B1.1,2,3, 23.0122-0131). I started using Ubuntu as the first test platform (instead of PI4/Nano) to avoid issues (such as camera drivers; PI4/Nano used their custom version of 18.04 Ubuntu). 
- [13.2 AI PI5](13.2-AI-CC-PI5)
- [13.3 AI PI4](13.3-AI-CC-PI4). Haarcascades, TF-lite, and mediapipe face meshes (document 2_B2, 23.0119-0121).
- [13.4 AI Jetson Nano](13.4-AI-CC-Jnano). OpenCV, haarcascades (documents 2_B3_2a-1, 2_B3_3a, 23.0110-0118; 2_B3_2a describes Nvidia tutorials, for which I had trouble getting the camera other drivers setup).
- [13.5 AI STM](13.5-AI-CC-STM). Covers AI implmentations on STM hardware.

Last section:
- [13.6 AI study](13.6-AI-Study). This section includes mainly the hands-on demos I did when I first started out studying AI. 


The following diagrams shows where the CC fits in the drone physically and functionally ("flight board" = CC). The second diagram is from Intelligent Quads.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a1ab00d8-4f72-4445-a64d-fbaf6f3c64f9)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7d3169c1-1ccb-40cc-9591-5681fd45652c)

<br>
<br>
<br>
<br>

-------------------------------------------------

## NOTES

##### Using AI and ML for Indoor Navigation and Position Planning using Markov... - Farhang Naderi

[PX4 Autopilot - Open Source Flight Control.](https://www.youtube.com/@PX4Autopilot)

https://www.youtube.com/watch?v=LufaBry92EA

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a7aa5ffd-f793-4a61-93e0-b60d52f23cf6)

1,647 views  Sep 22, 2021  [2021 PX4 Developer Summit](https://www.youtube.com/playlist?list=PLYy2pGCdhu7xlnSL29qYUfIBaiQZR3LCC)
Using AI and ML for Indoor Navigation and Position Planning using Markov localization Algorithm - Farhang Naderi, Eastern Mediterranean University
Speakers: Farhang Naderi
Indoor localization for drones is one of the challenging tasks in industry. As the indoor environment do not have access to GPS signal, other sources to provide velocity information are compulsory. In the proposed method, the drone will do localization using Machine Learning algorithm from a series of specific patterns on the ground. A camera is monuted horizontally under the drone' to capture frames on the ground in real-time and to process. Each specific pattern has been trained by ML algorithm to be recognized. The ML algorithm is processed by Google Coral TPU. The drone starts from a random place and moves over the patterns to update its initial random guess of the position. Using Markov algorithm these guesses' confidence is update over each new pattern. After 3 or 4 patterns, the drone is localized. The drone's stability is assured by using a vision sensor (Intel Realsense camera here) giving data through MAVROS to Pixhawk running PX4-Autopilot software on it. There is and additional camera that takes care of capturing the frames on the ground real time and to process. The work has lready been done amd the hardware is set up.





