**[Home](Home)** 

<!-- 
  - [The ZiptieAI project](The-ZiptieAI-project) 
  - [Why the name ZiptieAI?](Why-the-name-ZiptieAI)
-->

- [Why (you need) ZiptieAI](Why-ZiptieAI)
- [ZiptieAI overview (sites/motivation/phases)](Project-sites)
- [Wiki organization (4 epics)](Wiki-organization)
- [Blog (build/test progress)](Latest-progress)
<!--  
- [Wiki WIP (work in progress) phases](Dev-process-current)
- [Chinese brand components](Chinese-brand-components)  
-->

**[Getting into the air ASAP](Getting-into-the-air-ASAP)**


<!--    - [Avoiding walls and rabbit holes](Avoiding-walls-and-rabbit-holes)
  - [Platform 1: FPV (part 4a)](First-flight-fast-track)
  - [Platform 2: Pixhawk (part 4b)](Platform-2-Pixhawk) 
  - [Platform 3: Pixhawk + AI (part 5)](Platform-3-Pixhawk-AI) -->

<!--
**[Drone/AI Concepts](Concepts)** 24.0620 <<
- [The "Ziptie" part](The-Ziptie-part)
- [The "AI" part](The-AI-part)
- [Platform build goals](Mission-platforms)
-->


**[Reference](Part-7-Reference)**
- [Drone/AI Concepts](Concepts) 24.0620
- [Shopping list](Shopping-list) 
- [Tech overviews](7a-Tech-notes)
- [Config files](Part-7-Config-files)
<!--   - [Initial dev process (24.01)](Development-process) -->


----------------------

**EPIC 1 - Ziptie'd FPVs**

**(1) [FPV simulators](FPV-simulators)** (inav notes 0608)

**(2) [SBeeF405/INAV (1a)](Part-4-Basic-platform-build)** (24.0529)
- [1a Technical overviews (MODES; config?)](FPV-tech-overviews)
- [update INAV 24.0605](Update-INAV)
- [1a.1 Flight 1 (indoor test)](1a.1-SBee-INAV-first-flight)
- [1a.2 Flight 2 (GPS / flight modes)](1a.2-SBee-INAV-GPS-modes)
- [1a.3 Flight 3 (video)](1a.3-SBee-INAV-video)
  - [Goggles](FPV-goggles) 24.0605
  - [1a.3a Cam joystick](1a.3a-Cam-joystick) 24.0602
  - [1a.3b Smart audio / tramp / vtx table](1a.3b-Smart-audio)
  - [1a.3c VTX control in OSD](1a.3c-VTX-control-OSD)
  - [1a.3d SBee VTX tests 24.0603](1a.3d-SBee-VTX-tests)
- [1a.4 Flight 4 (carbon frame)](1a.4-SBee-INAV-carbon-frame)
- [1a.5 Flight 5 (missions / flight modes)](1a.5-SBee-INAV-tuning-missions)
- **[1a.6 Repair](1a.6-SBee-repair) 24.0620**
<!-- https://www.youtube.com/watch?v=5TFfkJmNmhY Mr.D uses HITL to fly mission .. MAKE SURE RTH WORKS!! -->

<!--
- [4a.1 (2) Test frame](4.2-Test-rig) 
- [4a.2 (1) Batteries](4.1-Batteries)
- [4a.3 (4) SBee F405/INAV config](4.5a-SpeedyBee-F405v3-config) 24.0514
- [4a.4 (3) RC config (Tx<>Rx<>FC)](4.3-Peripherals-config) 24.0515
- **[4a.5 Flight 1a (inside)](4a.5-Flight-1a)** 
- [4a.7 GPS config](4.7-Video-GPS-config) 24.0518
- [4a.8 FC modes (using GPS)](4a.8-FC-modes-using-GPS)
- **[4a.5 Flight 1b (crash)](4a.5-Flight-1)**
- [4a.11 Video config](4.7-Video-GPS-config) 24.0518
- **[4a.5 Flight 1c (crash+burn)](4a.5-Flight-1c)** 24.0523
- [4a.6 Carbon fiber frame](4.6-Flight-rig) 
- **[4a.9 Flight 2 (outside)](4a.8-Flight-2)**
- [4a.10 Mission](4a.7-Flight-modes-and-missions) 24.0521
- [4a.12 Tuning, etc](4a.12-Tuning) 
- **[4a.13 Flight 3 (HITL?/outside)](4a.13-Flight-3_missions-tuning)**
-->


**(3) [SBeeF405/BF (1b)](4a-2-Platform-1b-SBeeF405-Betaflight)**
- First installation 24.04

**(4) [SBeeF405/AP (1c)](4a-3-Platform-1c-SBeeF405-Ardupilot)**
- Installed 24.05, but no motor movement


----------------------

**EPIC 2 - Ziptie'd Pixhawks**

**(5) [Pix6c/PX4 (2a)](Part-4b-Basic-platform-build-6c)**
- [2a Tech overviews (config files?)](Pix-tech-overviews)
- [2a.1 Flight 1 (First flight (indoors))](2a.1-Pix-PX4-first-flight)
- [2a.2 Flight 2 (GPS / flight modes)](https://github.com/terrytaylorbonn/auxdrone/wiki/2a.2-Pix-PX4-second-outdoor-flight)
- [2a.3 Flight 3 (Mission)](2a.3-Pix-PX4-mission-test-flight)

<!--
**[4b Platform 2: Pixhawk6c/PX4](Part-4b-Basic-platform-build-6c)**
- [4b.1 Batteries](4.b1-Batteries)
- [4b.2 x500 frame](4b.2-x500-frame) TODO
- [4b.5 6c config](https://github.com/terrytaylorbonn/auxdrone/wiki/4b.5-Pixhawk-6c-config)
- [4b.6 6c (Video)/GPS config](https://github.com/terrytaylorbonn/auxdrone/wiki/4b.7-Video-GPS-config) TODO
- **[4b.7 6c Flight test](https://github.com/terrytaylorbonn/auxdrone/wiki/4b.6-Flight-rig)** TODO
-->

**(6) [Pix6c/AP (2b)](4b-2-Platform-2b-Pixhawk6c-Ardupilot)** 
- Installed 24.04, but no motor movement


----------------------

**EPIC 3 - Pix6c/PX4 AI**

**(7) [AI basic examples (2c)](6-Platform-3-Pixhawk6c-PX4-with-AI)** 24.0528
- [7.1 PI5](2c.1a-Add-PI5-and-camera) (TODO)
- [7.2 JNano](2c.1b-Add-JNano-and-camera) 24.0612 
  - [7.2.1 Kitchen build test](7.2.1-Pix6c-PX4-AI-JNano-kitchen-build-test)
  - [7.2.2 Flight build test in outdoors](7.2.2-Pix6c-PX4-AI-JNano-flight-build-test-in-outdoors)



<!--  
 - [JNano-6c connection](2c.1b-1-Jnano-6c-connection) 
- [Flight test 1](2c.1b-3-Flight-test-1)  -->


**(8) [FC HITL (sim) (3)](Part-3-Real-FC-HITL)**
- [3.1 HITL PX4](3.1-HITL-PX4) **24.0320**
- xx[3.2 HITL Ardupilot](3.2-HITL-Ardupilot)
- [3.3 HITL Matlab](3.3-HITL-Matlab)


**(9) [Total simulation (1)](Part-1-Total-simulation)**
- [1.1 Sim AP Core (SITL, Gaz, ROS)](1.1-Sim-AP-core)
- [1.2 Sim AP C++ mission as ROS node](1.2-Sim-AP-cpp-mission-as-ROS-node)
- [1.3a Sim AP AI Yolo obj recog](1.3a-Sim-AP-AI-yolo-obj-recog)
- [1.3b Sim AP Lidar obj avoid](1.3b-Sim-AP-lidar-obj-avoid)
- [1.4 Sim AP Drone swarm](1.4-Sim-AP-swarm)
- [1.5 Sim AP Flight planners](1.5-Sim-AP-flight-planners)
- [1.6 Sim PX4 Core (SITL, Gaz, ROS)](1.6-Sim-PX4-core) 24.0219
- [1.7 Sim PX4 Matlab UAV toolbox](1.7-Sim-PX4-Matlab-UAV-toolbox) 24.0222
- [1.8 Sim PX4 Matlab AI sim](1.8-Sim-Matlab-AI) 24.0225


**(10) [Firmware/APIs (5)](Part-5-Firmware-ROS-dev)** 

- [5.1 STM32 tools](https://github.com/terrytaylorbonn/auxdrone/wiki/5.1-STM32-tools)
- [5.2 FC firmware dev](5.2-FC-firmware-dev) **24.0512** 
  - [4.4 Firmware build](4.4-Firmware-build) 
- [5.3 FC firmware APIs](5.3-FC-firmware-APIs)  


**(11) [ROS ecosystem](5.4-ROS)** 

- (all ROS stuff)




**(12) [CC AI (2)](Part-2-Real-AI-HW)** 
- [2.1 AI Ubuntu](2.1-AI-Ubuntu) 
- [2.2 AI PI4](2.2-AI-PI4) 
- [2.3 AI Jetson Nano](2.3-AI-Jetson-Nano) 
- [2.4 AI STM](2.4-AI-STM) 24.0430
- [2.5 AI study](2.5-AI-study) 



----------------------


**EPIC 4 - Advanced platforms**



**(13) [Mission platforms (6b)](Part-6b-Mission-platforms)** 24.0508
- [6b.0a (FPV) Minefield mapping](6b.0a-Minefield-mapping)  
- [6b.0b (FPV) Stealth drone (burst comms)](6b.0b-Stealth-drone-burst-comms)  
- [6b.1 (AI) Mine clearance](6b.1-Mine-clearance)  
- [6b.2 (AI) Target lockon](6b.2-Target-lockon)  




**(14) [Special projects](Part-X-Special-projects)** 24.0602
- [X.6 Stealth (wired comms)](5.6-Stealth) (crsf arduino) 
  - [5.5 TxRx dev](5.5-TxRx-dev) 24.0512
- [X.2 ESP32 Radar](X.2-ESP32-Radar) 
- [X.3 OFlow, lidar, rangefinder](X.3-Optical-flow-lidar-range-finder) 


-------------------------

- [Notes 24.0618](Notes2)
- [Incoming](Part-7-Incoming)
<!--
- [5.1 STM32 tools](5.1-STM32-tools)  
- [Project demos](Project-demos)
- [SonicModell Baby AR](SonicModell-Baby-AR) 
- [Industry overview](Industry-overview) 
- [Other flight simulators](https://github.com/terrytaylorbonn/auxdrone/wiki/Other-flight-simulators)
- [Project challenges](Project-challenges)
- [Sim partial concepts](https://github.com/terrytaylorbonn/auxdrone/wiki/Sim-partial-concepts)
- [Documentation](Documentation)
- [Partial sim no Gaz](https://github.com/terrytaylorbonn/auxdrone/wiki/Partial-sim-no-Gaz)
- [Partial sim with Gaz](https://github.com/terrytaylorbonn/auxdrone/wiki/Partial-sim-with-Gaz)
- [Partial sim with gesture control](https://github.com/terrytaylorbonn/auxdrone/wiki/Partial-sim-with-gesture-control)

-->

