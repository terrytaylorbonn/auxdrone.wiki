24.0705 (epics 4,5 reorg'd into 4,5,6) *(after 6 months of working on this project, I might have finally gotten the core wiki org right)*

<!--
How the ZiptieAI wiki (and Gdrive docs) got started:
- I wanted to learn how to build intelligent drones.
- I (surprisingly) never found a complete guide to getting started building/flying drones. So I searched the internet for any demo I could get working. 
- I created this wiki (which I have probably reorg'd 100 times) and the Gdrive docx files as the primary documentation.
-->

### This wiki (a work in progress) starts out with
- **[Home](https://github.com/terrytaylorbonn/auxdrone/wiki/Home)**
- **[Getting into the air ASAP](Getting-into-the-air-ASAP)**. Focuses on the absolute essentials to get a basic drone into the air within 1-3 weeks (and to get an AI drone into the air within another month). If you want to build a drone ASAP, then click the link (no need to read further on this page).  
- **[Reference](Reference)**. 
  - [Drone/AI Concepts](Concepts) 24.0620
  - [Shopping list](Shopping-list). shows in detail how I ordered the parts I used. Most of the parts are from mainland China, so getting the right parts (with decent quality) and feeling confident about the safety of payment menthods was important.
  - [Tech overviews](Tech-overviews). Tech overviews + config files for the FPV/AI drone builds. 
  - [Config files](Config-files)






<!-- =============================================

  - [7a Tech notes](7a-Tech-notes). Eventually about 10 tech overview docs that describe the core 10 subsystems that you need to setup to get a full-featured working drone (I will write these docs becuause I have never found docs with a good understandable overview).<br>
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/25ed5a01-f8c7-447d-be3d-cdf6aaeba3ea)
  - [7b Config files](Part-7-Config-files). Most of the config of the drone (and a few other components) are totally define by these config files (that are rarely attached to Youtube expert demos). Store the various drone component config files and describe in the readme (*on the [Gdrive](https://drive.google.com/drive/folders/1R1ARg4jw0iTMR_6UeNNsEmrSWqSzS_05)*). <br>
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/87047c00-ca4b-40f1-9562-8aa5c64e20c7) ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/236017a1-dfe1-4d20-988b-729c2f38c835)

Then the first part (a wiki "part" has several, if not many, large word .docx files on its own [Gdrive](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm)):
- [1 Total simulation](Part-1-Total-simulation) ([Gdrive](https://drive.google.com/drive/folders/1O9oCog6AdZLO7T58Yyv8QL_9fuow7yXT)). Total simulation of the world and copter. You probably want to skip this, but it is interesting to explore all the basics (except using RC) of drones and AI without actually buying/building anything. But its not simple to set up.

*Note: The organization of this wiki reflects what I understood from reading various material. You read concepts, then (1) simulate, then for each part buying whatever parts you need ("shopping list"). Part 2 use AI HW (because AI is hard and putting a copter into the air is easy, so the experts led me to believe), thne (3) HITL, then platforms FPV (Sbee) and Pixhawk 6c. Then part 5 integrate AI, then build real mission platforms (long-term goal).  Its still a good overall wiki structure. But its probably best to skip the simulation until later (its more difficult often than necessary, and the value a beginner gets from it is quite limited).* 

====================================== -->

### The rest of the wiki is organized into 6 "epics":

- **[Epic 1: Build/fly FPV drone](Wiki-organization#epic-1-buildfly-fpv-drone)**. Build/fly a basic FPV drone (the best platform to learn the basics). These are cheaper, simpler drones that are not used as AI platforms. *You could compare an FPV to a Linux computer.*

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/8d2f9194-a097-45ab-b1cd-3026eaba1cb3)
- **[Epic 2: Build/fly Pixhawk drone](Wiki-organization#epic-2-buildfly-pixhawk-drone)**. Build/fly a Pixhawk drone (that will be used for AI). *You could compare a Pixhawk to a **(open source)** Windows computer.*

    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/c80e5f6a-445b-4101-a909-bcf4195521b2) 
- **[Epic 3: Add AI to Pixhawk drone](Wiki-organization#epic-3-add-ai-to-pixhawk-drone)**. Add AI to the Pixhawk drone.

    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4336b2af-6489-443f-9460-3afc6aeb93ad)
- **[Epic 4: Advanced AI](Wiki-organization#epic-4-advanced-ai)**. This epic is about taking the simple AI example from epic 3 to a new level. Writing (more) advanced Python programs and using advanced AI algorithms to control copter movement (the copter becomes "intelligent" and/or "autonomous"). A very sophisticated example would be a copter that could flight through the gates of a drone racing track (screenshot below).

    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f6c643a3-b346-41b4-86ea-dac0892ed69a)
- **[Epic 5: Advanced platforms](Wiki-organization#epic-5-advanced-platforms)**. Build/fly drones for real-world mission platforms and run total simulations.

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a1785b61-5ca9-4f12-9467-82912d24c284)
- **[Epic 6: Pie in the sky](Wiki-organization#epic-6-pie-in-the-sky)**. HITL, SITL, Matlab, and ROS. Great (?) tools that (based on my limited understanding) are more trouble than they are worth for the purposes of ZiptieAI. I spent a lot of time on them because a lot of videos convinced me they were needed.

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/8eab5a6a-92ea-48b7-bc27-f3adb6c85c8e)








----------------------------------------------------------------------------------------------
<!-- 1111111111111111111111111111111111111111111111111111111111111111111111111111111111111111 -->

### Epic 1: Build/fly FPV drone

*What makes building/flying your first drone so difficult are confusing tools, a massive hodgepodge of technologies, components from China, and a surprising lack of basic documentation. Its best to get acquainted with the drone ecosystem by first building a simple FPV drone.*

- [(1) FPV simulators](FPV-simulators) ([Gdrive](https://drive.google.com/drive/folders/1-DBcSZviCPJMUmKtzQwqMMzAUxE4rjrp)) (24.0529). These are useful simulators for beginners (unlike the amazingly complicated simulators I used in early 2024 (Gazebo, etc) for Pixhawk drones ([1 Total simulation](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-1-Total-simulation))). I added this to the wiki after crashing my first FPV drone endless times because I had no training on the RC sticks (I actually thought I would not need it). 

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f5525aa3-c531-4e8e-99b0-5a7eac7c19aa)

- [(2) SBeeF405/INAV (1a)](Part-2-SBeeF405-INAV) ([Gdrive](https://drive.google.com/drive/folders/1WlY6zvOpCwWWgh_mhLvZRCXwSPR9WZ7B)). The entire build process from charging batteries to outdoor flight testing. SpeedyBee is the FC (flight controller) manufacturer. INAV is the firmware (the code the FC runs to keep the copter stable). SBee/INAV is not really suitable for AI, but it (or SBee/Betaflight) is the best FC/firmware to start out with.  
   
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/1d635a95-94f2-4940-b556-d6186b0d5017) ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ca9cbd63-b045-4f0c-9375-6273cb6e3ef1)

- [(3) SBeeF405/BF (1b)](Part-3-SBeeF405-BF) ([Gdrive](https://drive.google.com/drive/folders/16cQvZeg9Tn5vi9HwBhBT6V1BLeBhnLTC)). Simply switch the previous SBee/INAV copter firmware to BF. How to backup platform 1 INAV then replace with Betaflight with minimal disruption/effort.

- [(4) SBeeF405/AP (Ardupilot) (1c)](Part-4-SBeeF405-AP) ([Gdrive](https://drive.google.com/drive/folders/1AShzYk7a4CeFIJlZP-QnlX20ecRZrdSW)). Not recommended, but I got to work partially. AP is normally used on Pixhawk drones, but it might make it possible to add AI to a SBee AP-based drone.


----------------------------------------------------------------------------------------------
<!-- 2222222222222222222222222222222222222222222222222222222222222222222222222222222222222222 -->

### Epic 2: Build/fly Pixhawk drone

*Pixhawk is a type of FC that comes in a plastic case (not just a bare metal board). Pixhawk FCs have more advanced functionality that makes them the best choice for drones with a companion computer (CC).*

- [(5) Pix6c/PX4 (2a)](Part-5-Pix6c-PX4) ([Gdrive](https://drive.google.com/drive/folders/104pkLrftQQUlhyl-oLAbFuMGUx39IbgD)). This is the best platform for an AI drone. The Pixhawk 6c FC and the PX4 firmware have the required functionality to support AI (and the copter frame is much bigger, making it possible to carry AI companion computers).

  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/388ee5cc-d458-4bf1-bac5-8f826076852c)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/54327a4c-606a-4016-9bc8-8759ed4febaf)

- [(6) Pix6c/AP (2b)](Part-6-Pix6c-AP) ([Gdrive](https://drive.google.com/drive/folders/1b7l00ONJXZ8_1NaKlu4GMcoe3LMnnh7f)). My experiences with Ardupilot have been less than positive. I spent a lot of time on it, and could not get the motors to work. In in any case, I documented my efforts (and I will figure out the motor problem eventually).

----------------------------------------------------------------------------------------------
<!-- 33333333333333333333333333333333333333333333333333333333333333333333333333333333333333 -->

### Epic 3: Add AI to Pixhawk drone

*The CC (companion computer) makes the drone "intelligent" by (1) gathering input from external sensors, (2) performing AI (such as object detection/recognition), and (3) sending (text-based) flight commands to the FC (basically the CC does what the pilot normally does with the sticks and switches on a radio controller (RC))*.

- For part 7 [AI cc + cam](Part-7-AI-cc---cam) you do 
  - [7.1 Nano](7.1-Nano). Config the nano/cam, get obj recog running, install qgc (with flatpak), config startup)
- Then do part (8a) [AI Nano PX4](Part-8a-AI-Nano-PX4)
  - [8a.1 Connect/code](8a.1-Nano%E2%80%90PX4-connect-code) 
    - ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b65594b5-b75f-4956-b81a-6f0f41b782b3)
  - [8a.2 Kitchen build/test](8a.2-Kitchen-build-test)
    - ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/fd09b93a-5ec1-4eb9-b15b-e01f82cc57c1)
  - [8a.3 Field build/test](8a.3-Field-build-test)
    - ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/65d6d7a5-9cd8-46c4-8442-e3dd5892a7fb)


How it works:
- The (1) camera output is (2) is analyzed (object recognition) by the CC which then (3) sends mission flight control messages to the flight controller. *Note: The AI commands to the FC (3) are very basic and can be tested without HITL or SITL simulation (which are complicated to setup). But future AI programs will be more complex, and should be tested with HITL/SITL (the next topics).*

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a6805ee0-09c6-4f1a-bb01-55fdb5269d67)
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a6b976b4-216e-4b25-8897-e96eff42f111)

<!-- 
  - ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/32d59743-af0e-48ce-b924-61c5f423394f)
- [(7) AI JNano (7.2)](Part-7-AI-Jnano)([Gdrive](https://drive.google.com/drive/folders/1eVXk6uqvKbY8qdOTGVSPfAdQDtaJMwVY)).
- [(8) AI PI5 (7.1)](Part-8-AI-PI5)([Gdrive](https://drive.google.com/drive/folders/1eVXk6uqvKbY8qdOTGVSPfAdQDtaJMwVY)). 
-->


----------------------------------------------------------------------------------------------
<!-- 44444444444444444444444444444444444444444444444444444444444444444444444444444444444444 -->

### Epic 4: Advanced AI


- [(9a) SIH (Software in hardware simulation) (Pix6c/PX4) (3)](Part-9-HITL) ([Gdrive](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t)). Simulate the world that the AI drone will fly in (using SIH; use the real drone peripherals such as the RC, Rx, camera, etc). This allows testing of the AI flight algorithms safely before the first real flight. 
 
   
  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f460ba2e-d6d4-4543-9ced-e3a14cb4b9b6)





- [(11) FC firmware API (Pix6c/PX4) (5)](Part-11-FC-FW-APIs) ([Gdrive](https://drive.google.com/drive/folders/19ndAol4RqISOryg_gOdvO7lopDKXeWjQ)). The Mavlink "server" runs on the FC. Other devices (CC, GCS's, etc) can use the FC Mavlink API (server) to interact with the FC by exchanging Mavlink messages with the FC using the following "local" (not on the FC; on the PC, CC, etc) "APIs":
  - PyMavLink
  - MavProxy (??) (can this be used as programmtic API?)
  - MavSDK
  - DroneKit
  - MAVROS (covered in next part (12) ROS)
  - For more info see [Drone Programming Libraries 2021 Intelligent Quads](https://www.youtube.com/watch?v=XpkEi7tFZGc) ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/074d6778-fe09-48b6-a84e-97eb2e63ba92)




- [(13) CC AI (+ Mavlink) (Pix6c/PX4) (2)](Part-13-AI-CC) ([Gdrive](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ)). 
  - Create the 
    - AI program (that performs, for example, object recognition) and the 
    - C++/Python program (that, based on AI program outputs, sends flight commands (mavlink) to the FC). 
  - Flight test in the
    - (1) simulated world (HITL, part (9)), ensuring that the Mavlink commands are safe, and then the  
    - (2) real world (field test).
      - ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/69caa04f-ba08-426d-90ae-04165bd4788a)


<!-- 
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4031da38-3964-41c0-856b-8877a8fab203)
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/53cbc096-667c-4c01-87fc-f63844aaa253) -->

<!-- ==============================================================================
- [5 Firmware/ROS dev](Part-5-Firmware-ROS-dev) 24.0528
This section (for now) describes , ROS, RC (TxRx), and stealth (wired comms).
- [3 FC (HITL)](Part-3-Real-FC-HITL) ([Gdrive](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t)). Same as part [2 AI HW](Part-2-Real-AI-HW), but with (below right in red) a real FC (Pixhawk 6c) (the rest of the copter (frame, motors, IMU, GPS, motor control, etc) are simulated). 
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5ed17020-96ec-4319-a8c9-f45fe64cc582)
- [2 AI HW](Part-2-Real-AI-HW) ([Gdrive](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ)). Same as part [1 Total simulation](Part-1-Total-simulation), but with (below right) a real companion computer and camera. 
      ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/93641216-7793-4312-9f9d-6696520f056c)
==============================================================================  -->



----------------------------------------------------------------------------------------------
<!-- 55555555555555555555555555555555555555555555 -->

### Epic 5: Advanced platforms 

*Firmware customization, Matlab , Specific mission platforms (such as minefield detection), special projects (such as the "stealth" drone).*


- [(14) Firmware dev (5)](Part-14-FW-dev) ([Gdrive](https://drive.google.com/drive/folders/1UB0YYRwvOiypQgdH-G6jRY56FckDb3-2)). Modify the FC firmware.

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/0b6d4199-2189-4e81-bc9c-62264fc4f628)



- [(15) Mission platforms (6b)](Part-15-Mission-platforms) ([Gdrive](https://drive.google.com/drive/folders/158_a34is7AVfi7hRweCoC_W-FCPKO1f2)). (future) Describe how to build specific types of intelligent drones for various missions.

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/2afac865-4fb6-4457-b603-b797acfde605)

- [(16) Special (drone) projects](Part-16-Special-projects) ([Gdrive](https://drive.google.com/drive/folders/1xBfN6KBiBVqFI86-ckxt-OuqaRzE2iqg)) 24.0602
This section (created 24.0602) is for "special" projects, such as Stealth (wired comms), ESP32 Radar, etc.

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/cfbe1f6b-570a-4a34-a731-d68fa4c83bc4)



----------------------------------------------------------------------------------------------
<!-- 666666666666666666666666666666666666666 -->

### Epic 6: Pie in the sky 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/29a859c7-4d76-4f1e-b62a-bffb6e0b4e17)


**HITL, SITL, Matlab, and ROS** for ZiptieAI drone purposes are basically PITS "[Pie in the sky](https://www.britannica.com/dictionary/pie-in-the-sky)". PITS means
- Too complex. You require an entire dev team to integrate. Especially with the AI routines *(AI is a core focus of ZiptieAI)*. Since I am learning this stuff on my own, a big focus is avoid rabbit holes and PITS.
- Whats the point? Sure if you are building customized proprietary drones with a big dev team, then fine. But that's not the ZiptieAI focus *(ziptie'ing components is a core focus on ZiptieAI).* 

In particular for each PITS item:
- **HITL**. Takes too much PC power, slow, and dont need the fancy 3d graphics. The objective is to "sanity-check" AI routines. Just use SIH. It works, gets the job done.
- **SITL**. I got my start with SITL with an Intelligent Quads tutorial. But he stayed totally on simulation, and I think I am starting to understand why (more below).
- **ROS**. With all its crazy versioning complexity (and the silly version names with the silly turtles, rather than just using version numbers). And 
- **SITL/ROS**. How to get these running on JNano and functioning realistically while running AI routines... what a rabbit hole. Seems that all the Youtube demos/tutorials are either 
  - (1) custom hardware you can buy (ROS), 
  - (2) running on a Linux machine (a clean machine with a specific version), or 
  - (3) using simulation (convenient; but going from simulation to real HW?). 
- **Matlab**. Good chance I am wrong about this (exploring Matlab more is near term focus). I need to study more. But again for ZiptieAI purposes, seems to me that:
  - Proprietary. Very. Probably expensive. You might need quite a few modules to do anything.
  - Outdated, chaotic docs. 
  - Whats the value for ZiptieAI?


- [(9) HITL (Partial simulation) (Pix6c/PX4) (3)](Part-9-HITL) ([Gdrive](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t)). Simulate the world that the AI drone will fly in (HITL; use the real drone peripherals such as the RC, Rx, camera, etc). This allows testing of the AI flight algorithms safely before the first real flight. 
 
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5ed17020-96ec-4319-a8c9-f45fe64cc582) ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/9d2696c5-ac04-4bc3-b72d-74e875e0e745)
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/3c250f76-41a6-4fcc-ad84-b37070e11868) ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ea1b108f-9041-411b-b899-165c8a204b36)



- [(10) SITL (Total simulation) (SITL) (Pix6c/PX4) (1)](Part-10-SITL) ([Gdrive](https://drive.google.com/drive/folders/1O9oCog6AdZLO7T58Yyv8QL_9fuow7yXT)). **I dont see the value of SITL for the ZiptieAI goals.** I left it in this wiki for now, however, because its
  - good overview of SITL and copter function in general, and its 
  - Total simulation is based on a Youtube series from Intelligent Quads(that I started out with) that is a great complete intro to drones (other than ZiptieAI, its the only complete drone intro that I know of (the IQ tutorial only covers simulation))
  - SITL is in some ways easier and probably accurate enough for simple AI flight algorithms.
  - ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ca738f32-6e69-485b-bcaf-e7074b08d8b1)
 


- [(14b) Matlab (added 24.0625)](Part-14b-Matlab) ([Gdrive](https://drive.google.com/drive/folders/1pMsWzeVR_GP5C8AD4cPai_ejPkjF6TC6)). Matlab has a very large and advanced set of capabilites for developing drones. But it has a big learning curve and convoluted, confusing docs. I have only done a few simple examples. **Matlab is good about giving out demo/student trial licenses.** *Below: A lidar simulation on my PC that was surprisingly easy to run)*.  

  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/af3832b2-8d34-4bec-8bd2-5244be052b08)



- [(12) ROS ecosystem (Pix6c/PX4)](Part-12-ROS) ([Gdrive](https://drive.google.com/drive/folders/1D5M0QgHdxAefAlYKGQsw_JuxuggetWDP)). ROS is a messaging software whose node master runs on the CC and slave nodes run on ROS-enabled devices (cameras, lidar, the CC itself, etc). Rather than dealing with complicated drivers or custom interfaces,  ROS nodes used the ROS master to publish messages that other devices can subscribe to. 
  - ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/d89ca866-6396-47e9-a812-aafbe149e9e4) 


<!--
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/69192cf2-f77a-490e-a7ff-158d8d19c606)
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/8cde65ab-7fb7-4d66-b4cd-085e571bb184)  
-->


