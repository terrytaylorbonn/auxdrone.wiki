In this part 2 ([Gdrive](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ)) a real CC (companion computer, PI4/Nano) is used (all other components and the world are simulated). 

   
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b7b8865c-92ee-4ae4-8be0-63aa5f9a60db) ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/93641216-7793-4312-9f9d-6696520f056c)


The goals for the tests in this section include

- (1) Fly sim copter (with sim FC),
- (2) stand in front of the (real) camera,
- (3) the (real) CC recognizes that I am human OR recognizes a guesture and
- (4) in response the (real) CC sends a MAVlink flight command to the sim FC (in this example to land the copter).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/2025baa1-741f-4299-a0f3-5994403f855b)

<!--
I tried quite a few object recognition AI routines on Ubuntu (PI4/Nano both use a modified version of 18.04). My main concern at this time (24.0312) is to have just some kind of object recognition AI running on the PI4/Nano (not in a browser or in a notebook) so that I can test it on 
- [Part 3 Real FC (HITL)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-3-Real-FC-HITL)
- [Part 4 (C) Flight ready platform](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-4-Flight-ready-platform)
-->

The first 4 sections of this Part B ([Gdrive folder](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ)) describe how I got a few AI routines (I tried quite a few the first time around) running on the following platform HW:

- **[AIHW1 Ubuntu](AIHW1-Ubuntu)**. Haarcascades and mediapipe gestures running on the Ubuntu (documents 2_B1.1,2,3, 23.0122-0131). I started using Ubuntu as the first test platform (instead of PI4/Nano) to avoid issues (such as camera drivers; PI4/Nano used their custom version of 18.04 Ubuntu).

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/1edaafa5-a92e-43aa-bc46-3fa0f2887957)

- **[AIHW2 PI4](AIHW2-PI4)**. Haarcascades, TF-lite, and mediapipe face meshes (document 2_B2, 23.0119-0121). 

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5eeba85e-9e5d-415d-ab90-8e28d49ecbca)

- **[AIHW3 Nvidia](AIHW3-Nvidia)**. OpenCV, haarcascades (documents 2_B3_2a-1, 2_B3_3a, 23.0110-0118; 2_B3_2a describes Nvidia tutorials, for which I had trouble getting the camera other drivers setup).

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e0073f2d-cf60-4f04-83f4-5534c6a27913)

- **[AIHW4 STM](https://github.com/terrytaylorbonn/auxdrone/wiki/AIHW4-STM)**. Covers AI implmentations on STM hardware.

The last section covers:

- [AIHW5 AI research](https://github.com/terrytaylorbonn/auxdrone/wiki/AIHW5-AI-research). This section includes mainly the hands-on demos I did when I first started out studying AI. 
