*(reorg'd 24.0607.. after 6 months of working on this project, I think I finally got the core conceptual wiki structure right)*

How the ZiptieAI wiki (and Gdrive docs) got started:
- I wanted to learn how to build intelligent drones.
- I (surprisingly) never found a complete guide to getting started building/flying drones. So I searched the internet for any demo I could get working. 
- I created this wiki (which I have probably reorg'd 100 times) and the Gdrive docx files as the primary documentation.

This wiki (a work in progress) starts out with
- **[Getting into the air ASAP](Getting-into-the-air-ASAP)**. Focuses on the absolute essentials to get a basic drone into the air within 1-3 weeks (and to get an AI drone into the air within another month). If you want to build a drone ASAP, then click the link (no need to read further on this page).  
- [Concepts](Concepts).
- [Reference](Part-7-Reference). 
  - Shopping list shows in detail how I ordered the parts I used. Most of the parts are from mainland China, so getting the right parts (with decent quality) and paying safely was a challenge (I worked in China for years).
  - Tech overviews + config files for the FPV/AI drone builds. Amazingly none of the Youtube expert videos provide such info.

<!-- =============================================

  - [7a Tech notes](7a-Tech-notes). Eventually about 10 tech overview docs that describe the core 10 subsystems that you need to setup to get a full-featured working drone (I will write these docs becuause I have never found docs with a good understandable overview).<br>
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/25ed5a01-f8c7-447d-be3d-cdf6aaeba3ea)
  - [7b Config files](Part-7-Config-files). Most of the config of the drone (and a few other components) are totally define by these config files (that are rarely attached to Youtube expert demos). Store the various drone component config files and describe in the readme (*on the [Gdrive](https://drive.google.com/drive/folders/1R1ARg4jw0iTMR_6UeNNsEmrSWqSzS_05)*). <br>
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/87047c00-ca4b-40f1-9562-8aa5c64e20c7) ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/236017a1-dfe1-4d20-988b-729c2f38c835)

Then the first part (a wiki "part" has several, if not many, large word .docx files on its own [Gdrive](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm)):
- [1 Total simulation](Part-1-Total-simulation) ([Gdrive](https://drive.google.com/drive/folders/1O9oCog6AdZLO7T58Yyv8QL_9fuow7yXT)). Total simulation of the world and copter. You probably want to skip this, but it is interesting to explore all the basics (except using RC) of drones and AI without actually buying/building anything. But its not simple to set up.

*Note: The organization of this wiki reflects what I understood from reading various material. You read concepts, then (1) simulate, then for each part buying whatever parts you need ("shopping list"). Part 2 use AI HW (because AI is hard and putting a copter into the air is easy, so the experts led me to believe), thne (3) HITL, then platforms FPV (Sbee) and Pixhawk 6c. Then part 5 integrate AI, then build real mission platforms (long-term goal).  Its still a good overall wiki structure. But its probably best to skip the simulation until later (its more difficult often than necessary, and the value a beginner gets from it is quite limited).* 

====================================== -->

The rest of the wiki is organized into 4 "epics":

- **[Epic 1: Ziptied FPVs](Wiki-organization#epic-1-ziptied-fpvs)**. Build/fly a basic FPV drone (the best platform to learn the basics). These are cheaper, simpler drones that are not used as AI platforms. *You could compare an FPV to a Linux computer.*

- 1 To build an FPV drone (one of the following):
  - [1a: SBeeF405/INAV](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-4-Basic-platform-build) 
  - [1b: SBeeF405/BF](https://github.com/terrytaylorbonn/auxdrone/wiki/4a-2-Platform-1b-SBeeF405-Betaflight)<br>
    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/8d2f9194-a097-45ab-b1cd-3026eaba1cb3)
- 2 To build a Pixhawk drone with AI ([2c: Pix6c/PX4 + AI](https://github.com/terrytaylorbonn/auxdrone/wiki/6-Platform-3-Pixhawk6c-PX4-with-


- **[Epic 2: Ziptied Pixhawks](Wiki-organization#epic-2-ziptied-pixhawks)**. Build/fly a Pixhawk drone (that will be used for AI). *You could compare a Pixhawk to a **(open source)** Windows computer.*

    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/c80e5f6a-445b-4101-a909-bcf4195521b2) 

- **[Epic 3: Pixhawk AI](Wiki-organization#epic-3-pixhawk-ai)**. Add AI to the Pixhawk drone.

- 2 To build a Pixhawk drone with AI ([2c: Pix6c/PX4 + AI](https://github.com/terrytaylorbonn/auxdrone/wiki/6-Platform-3-Pixhawk6c-PX4-with-AI))<br> 
 ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4336b2af-6489-443f-9460-3afc6aeb93ad)



- **[Epic 4: Advanced platforms, total sim](Wiki-organization#epic-4-advanced-platforms-total-sim)**. Build/fly drones for real-world mission platforms and run total simulations.




- 3 To build [mission platforms](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-6b-Mission-platforms) based on FPV or Pixhawk+AI<br>
    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a1785b61-5ca9-4f12-9467-82912d24c284)







----------------------------------------------------------------------------------------------
<!-- 1111111111111111111111111111111111111111111111111111111111111111111111111111111111111111 -->

### Epic 1: Ziptied FPVs

*What makes building/flying your first drone so difficult are confusing tools, a massive hodgepodge of technologies, components from China, and a surprising lack of basic documentation. Its best to get acquainted with the drone ecosystem by first building a simple FPV drone.*

- [(1) FPV simulators](FPV-simulators) ([Gdrive](https://drive.google.com/drive/folders/1-DBcSZviCPJMUmKtzQwqMMzAUxE4rjrp)) (24.0529). These are useful simulators for beginners (unlike the amazingly complicated simulators I used in early 2024 (Gazebo, etc) for Pixhawk drones ([1 Total simulation](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-1-Total-simulation)). I added them after crashing my first FPV drone endless times because I had no training on the RC sticks (I actually thought I would not need it). 

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f5525aa3-c531-4e8e-99b0-5a7eac7c19aa)

- [(2) SBeeF405/INAV (1a)](Part-4-Basic-platform-build) ([Gdrive](https://drive.google.com/drive/folders/1WlY6zvOpCwWWgh_mhLvZRCXwSPR9WZ7B)). The entire build process from charging batteries to outdoor flight testing. SpeedyBee is the FC (flight controller) manufacturer. INAV is the firmware (the code the FC runs to keep the copter stable). SBee/INAV is not really suitable for AI, but it (or SBee/Betaflight) is the best FC/firmware to start out with.  
   
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/1d635a95-94f2-4940-b556-d6186b0d5017) ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ca9cbd63-b045-4f0c-9375-6273cb6e3ef1)

- [(3) SBeeF405/BF (1b)](4a-2-Platform-1b-SBeeF405-Betaflight) ([Gdrive](https://drive.google.com/drive/folders/16cQvZeg9Tn5vi9HwBhBT6V1BLeBhnLTC)). Simply switch the previous SBee/INAV copter firmware to BF. How to backup platform 1 INAV then replace with Betaflight with minimal disruption/effort.

- [(4) SBeeF405/AP (Ardupilot) (1c)](4a-3-Platform-1c-SBeeF405-Ardupilot) ([Gdrive](https://drive.google.com/drive/folders/1AShzYk7a4CeFIJlZP-QnlX20ecRZrdSW)). Not recommended, but I got to work partially. AP is normally used on Pixhawk drones, but it might make it possible to add AI to a SBee AP-based drone.


----------------------------------------------------------------------------------------------
<!-- 2222222222222222222222222222222222222222222222222222222222222222222222222222222222222222 -->

### Epic 2: Ziptied Pixhawks

*Pixhawk is a type of FC that comes in a plastic case (not just a bare metal board). Pixhawk FCs have more advanced functionality that makes them the best choice for drones with a companion computer (CC).*

- [(5) Pix6c/PX4 (2a)](Part-4b-Basic-platform-build-6c) ([Gdrive](https://drive.google.com/drive/folders/104pkLrftQQUlhyl-oLAbFuMGUx39IbgD)). This is the best platform for an AI drone. The Pixhawk 6c FC and the PX4 firmware have the required functionality to support AI (and the copter frame is much bigger, making it possible to carry AI companion computers).

  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/388ee5cc-d458-4bf1-bac5-8f826076852c)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/54327a4c-606a-4016-9bc8-8759ed4febaf)

- [(6) Pix6c/AP (2b)](4b-2-Platform-2b-Pixhawk6c-Ardupilot) ([Gdrive](https://drive.google.com/drive/folders/1b7l00ONJXZ8_1NaKlu4GMcoe3LMnnh7f)). My experiences with Ardupilot have been less than positive. I spent a lot of time on it, and could not get the motors to work. In in any case, I documented my efforts (and I will figure out the motor problem eventually).

----------------------------------------------------------------------------------------------
<!-- 33333333333333333333333333333333333333333333333333333333333333333333333333333333333333 -->

### Epic 3: Pixhawk AI 

*The CC (companion computer) makes the drone "intelligent" by (1) gathering input from external sensors, (2) performing AI (such as object detection/recognition), and (3) sending (text-based) flight commands to the FC (basically the CC does what the pilot normally does with the sticks and switches on a radio controller (RC))*.

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a6805ee0-09c6-4f1a-bb01-55fdb5269d67)



- [(7) AI basic examples (Pix6c/PX4) (2c)](6-Platform-3-Pixhawk6c-PX4-with-AI) ([Gdrive](https://drive.google.com/drive/folders/1eVXk6uqvKbY8qdOTGVSPfAdQDtaJMwVY)). Build/fly a drone with basic AI functionality: The (1) camera output is (2) is analyzed (object recognition) by the CC which then (3) sends mission flight control messages to the flight controller. *Note: The AI commands to the FC (3) are very basic and can be tested without HITL or SITL simulation (which are complicated to setup). But future AI programs will be more complex, and should be tested with HITL/SITL (the next topics).*

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a6b976b4-216e-4b25-8897-e96eff42f111)

- [(8) HITL (Partial simulation) (Pix6c/PX4) (3)](Part-3-Real-FC-HITL) ([Gdrive](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t)). Simulate the world that the AI drone will fly in (HITL). This allows testing of the AI flight algorithms safely before the first real flight.
 
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/8cde65ab-7fb7-4d66-b4cd-085e571bb184)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5ed17020-96ec-4319-a8c9-f45fe64cc582)


- [(9) SITL (Total simulation) (SITL) (Pix6c/PX4) (1)](Part-1-Total-simulation) ([Gdrive](https://drive.google.com/drive/folders/1O9oCog6AdZLO7T58Yyv8QL_9fuow7yXT)). HITL is probably the preferred simulation, but SITL is in some ways easier and probably accurate enough for simple AI flight algorithms. *Total simulation is based on a Youtube series (that I started out with) that is a great complete intro to drones.*      

  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ca738f32-6e69-485b-bcaf-e7074b08d8b1)
 



- [(10) Firmware/APIs (Pix6c/PX4) (5)](Part-5-Firmware-ROS-dev) ([Gdrive](https://drive.google.com/drive/folders/19ndAol4RqISOryg_gOdvO7lopDKXeWjQ)). Explore the FC firmware ecosystem (STM32 tools, firmware dev, firmware APIs (MavLink, MavSDK, etc)) to understand what FC functionality is available to the CC.

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/9d7631c7-0316-452f-ad14-e077cc0d8751)

- [(11) ROS ecosystem (Pix6c/PX4)](5.4-ROS) ([Gdrive](https://drive.google.com/drive/folders/1D5M0QgHdxAefAlYKGQsw_JuxuggetWDP)). ROS is a messaging software whose node master runs on the CC and slave nodes run on ROS-enabled devices (cameras, lidar, the CC itself, etc). Rather than dealing with complicated drivers or custom interfaces,  ROS nodes used the ROS master to publish messages that other devices can subscribe to. 

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/69192cf2-f77a-490e-a7ff-158d8d19c606)

<!--   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/d89ca866-6396-47e9-a812-aafbe149e9e4)  -->


- [(12) CC AI (Pix6c/PX4) (2)](Part-2-Real-AI-HW) ([Gdrive](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ)). 
  - Create the 
    - AI program (that performs, for example, object recognition) and the 
    - C++/Python program (that, based on AI program outputs, sends flight commands to the FC). 
  - Flight test in the
    - (1) simulated world and then the  
    - (2) real world.

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/53cbc096-667c-4c01-87fc-f63844aaa253) ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4031da38-3964-41c0-856b-8877a8fab203)


<!-- ==============================================================================

- [5 Firmware/ROS dev](Part-5-Firmware-ROS-dev) 24.0528
This section (for now) describes , ROS, RC (TxRx), and stealth (wired comms).

- [3 FC (HITL)](Part-3-Real-FC-HITL) ([Gdrive](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t)). Same as part [2 AI HW](Part-2-Real-AI-HW), but with (below right in red) a real FC (Pixhawk 6c) (the rest of the copter (frame, motors, IMU, GPS, motor control, etc) are simulated). 

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5ed17020-96ec-4319-a8c9-f45fe64cc582)

- [2 AI HW](Part-2-Real-AI-HW) ([Gdrive](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ)). Same as part [1 Total simulation](Part-1-Total-simulation), but with (below right) a real companion computer and camera. 
   
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/93641216-7793-4312-9f9d-6696520f056c)

==============================================================================  -->



----------------------------------------------------------------------------------------------
<!-- 444444444444444444444444444444444444444444444444444444444444444444444 -->

### Epic 4: Advanced platforms, total sim 

*Specific mission platforms (such as minefield detection), special projects (such as the "stealth" drone), and total simulation (my updated and simplified version of a sim tutorial from Intelligent Quads). I got my start in drones doing the IQ tutorial series, which, other than ZiptieAI, is the only complete drone intro that I know of (the IQ tutorial only covers simulation).*


- [(13) Mission platforms (6b)](Part-6b-Mission-platforms) ([Gdrive](https://drive.google.com/drive/folders/158_a34is7AVfi7hRweCoC_W-FCPKO1f2)). (future) Describe how to build specific types of intelligent drones for various missions.

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/2afac865-4fb6-4457-b603-b797acfde605)

- [(14) Special (drone) projects](Part-X-Special-projects) ([Gdrive](https://drive.google.com/drive/folders/1xBfN6KBiBVqFI86-ckxt-OuqaRzE2iqg)) 24.0602
This section (created 24.0602) is for "special" projects, such as [X.6 Stealth (wired comms)](https://github.com/terrytaylorbonn/auxdrone/wiki/5.6-Stealth) and [X.2 ESP32 Radar](https://github.com/terrytaylorbonn/auxdrone/wiki/X.2-ESP32-Radar).

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/cfbe1f6b-570a-4a34-a731-d68fa4c83bc4)


----------------------------------------------------------

- [Incoming](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-7-Incoming) ([Gdrive](https://drive.google.com/drive/folders/1ODDVUcJYQ3be0xZL5ndHu6XoU0W5KvGq)). Incoming topics to add.
