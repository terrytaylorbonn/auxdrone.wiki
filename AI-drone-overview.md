![image](https://github.com/user-attachments/assets/a1b0eadd-0cef-4531-b63f-a7b848918d98)

26.0131

# ZAI 1 AI DRONE EPICS

26.0215 TOC (taken out of right sidebar)

- [Getting into the air ASAP](https://github.com/terrytaylorbonn/auxdrone/wiki/Getting-into-the-air-ASAP)
- [Reference](https://github.com/terrytaylorbonn/auxdrone/wiki/Reference)
- Epics
  - 1 - [Build/fly FPV drone](https://github.com/terrytaylorbonn/auxdrone/wiki/Epic-1-Build-and-fly-FPV-drone)
  - 2 - [Build/fly Pixhawk drone](https://github.com/terrytaylorbonn/auxdrone/wiki/Epic-2-Build-and-fly-Pixhawk-drone)
  - 3 - [Add AI to Pixhawk drone](https://github.com/terrytaylorbonn/auxdrone/wiki/Epic-3-Add-AI-to-Pixhawk-drone)
  - 4 – [Basic Autonomy](https://github.com/terrytaylorbonn/auxdrone/wiki/Epic-4-Basic-autonomy)
  - 5 – [Advanced Autonomy](https://github.com/terrytaylorbonn/auxdrone/wiki/Epic-5-Advanced-autonomy)
  - 7 – [Mission platforms / spec projects](https://github.com/terrytaylorbonn/auxdrone/wiki/Epic-7-Mission-platforms-and-special-projects)
  - 8 – [PITS (Pie in the sky)](https://github.com/terrytaylorbonn/auxdrone/wiki/Epic-8-PITS-Pie-in-the-sky)


-------------

<!-- [Epic 6 Project management](Epic-6-Project-management) added (includes **[APIs/SDK docs](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-63-APIs)**.* -->

*Recommended recent links of interest:*
- *24.0818 [Epic 5 Advanced autonomy](Epic-5-Advanced-autonomy) added (includes [Kalman KK](https://github.com/terrytaylorbonn/auxdrone/wiki/20-Kalman-KK) (KK = Kamikadze)).*
- *24.0803 [(Blog) Simplified/verified version of Nvidia (Dusty) AI fundamentals course](Blog#240730-0803-simplified-version-of-nvidia-dusty-ai-fundamentals-course)*.
- *24.0730 [(Blog) Nano object interference works on my home office Kyiv setup](Blog#240730-dusty-demos-s3e2--image-classification-inference-works-on-nano-in-kyiv)*.
- *24.0703 [(Blog) SIH + object detection + mission interrupt working](Blog#240703-sih--object-detection--mission-interrupt-working--big-milestone)*.
- *24.0626 Created a [Youtube playlist for ZiptieAI](https://www.youtube.com/playlist?list=PLmnFkPProsgNIudvrzATlQk4UHZL5kDlg).*<br>
- *24.0619 First successful AI object recognition (of a person) flight test [**(video)**](https://drive.google.com/file/d/1-6VjV4IWqmLufwK3L3T3u-JGvlRBZUGo) ([**blog**](https://github.com/terrytaylorbonn/auxdrone/wiki/Blog#240619-evening--first-successful-ai-object-recognition-person--cc-forces-land--outdoor-test-)) ([wiki page](7.2.2-Pix6c-PX4-AI-JNano-flight-build-test-in-outdoors)) ([Gdrive](https://drive.google.com/drive/folders/1eVXk6uqvKbY8qdOTGVSPfAdQDtaJMwVY)).* 


<!-- 

- *24.0724 [(Blog) Working on Nvidia Jetson Nano examples (image classification, object detection, semantic segmentation)](Blog#240723-nano-ai--dusty-demos)*.

ZiptieAI (a work-in-progress that I started 6 months ago) provides detailed instructions and conceptual guidance for building AI drones. I worked without assistance and with no prior experience with drones/AI. Therefore this wiki has been modified constantly, but now the organization and concepts are fairly stable.-->

I started the [ZiptieAI wiki](https://github.com/terrytaylorbonn/auxdrone/wiki) (and [Gdrive**](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm)) in early 2024 to organize the detailed instructions and conceptual guidance I was creating for building AI drones (I was updating/rewriting instructions I found in the internet). Since I had no prior experience with drones/AI and I worked without assistance, the wiki has been a very "dynamic" work-in-progress. However, recently the organization and concepts have finally stabilized. <!-- This wiki (WIP) describes in detail what I did (without assistance and no prior experience). -->

** *Note that at this stage the Gdrive docx files are mostly my lab notes. I scoured the internet for any demos I could get working (without assistance), and noted down the (often many) missing details. So these files are sometimes a bit chaotic. I still need to clean up these documents (a big job).*

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/70e62137-ad06-4ee0-9e8f-01a77ac879d5)

<!--
When I started, I needed something like ZiptieAI, but never found it. So I decided to create it. My approach was to
- 1 Research existing docs.
- 2 Duplicate any hands-on tutorials that I could get working.
- 3 Document in detail and (most importantly) create a logical explanation of the core concepts. 
-->

If you want to get started right now building your first drone, then skip to **[Getting into the air ASAP](https://github.com/terrytaylorbonn/auxdrone/wiki/Getting-into-the-air-ASAP)**.

<!--
 for detailed step-by-step instructions to
- Build/fly your first 2 drones (reference implmentations of a small FPV drone and a larger AI drone)
- Add AI to the larger drone
-->

The following is a quick intro to ZiptieAI and this wiki: 

<!-- 
  - [The ZiptieAI project](The-ZiptieAI-project) 
  - [Why the name ZiptieAI?](https://github.com/terrytaylorbonn/auxdrone/wiki/Why-the-name-ZiptieAI)

-->


- [The race](The-race)
- [Why (you need) ZiptieAI](Why-(you-need)-ZiptieAI)
- [Why (I created) ZiptieAI](Why-(I-created)-ZiptieAI)
- [Wiki organization) (6 epics)](Wiki-organization)
- [Blog](Blog)
  - [Blog (old)](https://github.com/terrytaylorbonn/auxdrone/wiki/Blog-(old))
- [Conferences](https://github.com/terrytaylorbonn/auxdrone/wiki/Conferences)


------------

*Note: There are also 2 websites that are (for now) just (probably out-of-date) placeholders:*

- *[ZiptieAI webpage](https://ziptieai.com/). A short overview page.*
- *[Docs website](https://docs.ziptieai.com/). Drone/AI process documentation site. For now this is just a skeleton site (its out-of-date).*


<!-- =======================================================================

- **[This wiki](https://github.com/terrytaylorbonn/auxdrone/wiki)**.  The most up-to-date info.
- **[Gdrive](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm)**. Contains the core step-by-step (draft) documents (.docx) that provide the detailed info required to DIY.  



*I have rearranged the Git topics several times. So you may notice page headings that dont match the "TOC" on the right. I'll fix this later (page name changes are problematic).*


- [Latest progress](Latest-progress) (this is basically my personal blog)
- [Project sites](Project-sites)
- **[Wiki organization](Wiki-organization)** 
- [Why ZiptieAI?](Why-ZiptieAI)
- [Why the name ZiptieAI?](Why-the-name-ZiptieAI)


*One of the main goals ZiptieAI is to avoid [the rabbit holes of getting started with drones](https://www.youtube.com/watch?v=YFUZN3QIwJ0). Note that the linked youtube is fun to watch, and provides a lot of great general advice. But it provides no detailed documentation, no specific path to take (typical of youtube videos), and the last 2/3 is about racing. When you really start to build/fly, you don't need entertaining videos (especially about racing), but rather dry straight-to-the-point step-by-step guidance that enables you to get into the air ASAP. That is truly exciting. That is ZiptieAI (WIP).*  -->

<!-- (note the link to [Radiomaster TX16S Beginner's How To Series](https://www.youtube.com/playlist?list=PL1fGEpsCNIpYLt6lJq8HiRf6XE5-t0mST)) -->

# FULL SIDEBAR (26.0131)

  - [The race](https://github.com/terrytaylorbonn/auxdrone/wiki/The-race)
  - [Why (you need) ZiptieAI](https://github.com/terrytaylorbonn/auxdrone/wiki/Why-(you-need)-ZiptieAI)
  - [Why (I created) ZiptieAI](https://github.com/terrytaylorbonn/auxdrone/wiki/Why-(I-created)-ZiptieAI)
  - [Wiki organization (6 epics)](https://github.com/terrytaylorbonn/auxdrone/wiki/Wiki-organization) (outdated)
  - [Blog (latest)](https://github.com/terrytaylorbonn/auxdrone/wiki/Blog)
    - [Blog (old)](https://github.com/terrytaylorbonn/auxdrone/wiki/Blog-(old))
  - [Conferences](https://github.com/terrytaylorbonn/auxdrone/wiki/Conferences)
- [Getting into the air ASAP](https://github.com/terrytaylorbonn/auxdrone/wiki/Getting-into-the-air-ASAP)
- (0) [Reference](https://github.com/terrytaylorbonn/auxdrone/wiki/Reference)
  - [0.1 Drone/AI Concepts](https://github.com/terrytaylorbonn/auxdrone/wiki/Concepts)
  - [0.2 Shopping list](https://github.com/terrytaylorbonn/auxdrone/wiki/Shopping-list)
  - [0.3 Tech overviews](https://github.com/terrytaylorbonn/auxdrone/wiki/Tech-overviews)
  - [0.4 Config files](https://github.com/terrytaylorbonn/auxdrone/wiki/Config-files)

- EPIC 1 - [Build/fly FPV drone](https://github.com/terrytaylorbonn/auxdrone/wiki/Epic-1-Build-and-fly-FPV-drone)
  - (1) [FPV simulators](https://github.com/terrytaylorbonn/auxdrone/wiki/FPV-simulators) (inav notes 0608)
  - (2) [SBeeF405/INAV (1a)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-2-SBeeF405-INAV)
    - [2.0 Technical overviews](https://github.com/terrytaylorbonn/auxdrone/wiki/2.0-Tech-overviews)
    - [2.1 MVP](https://github.com/terrytaylorbonn/auxdrone/wiki/2.1-MVP) (min viable platform)
    - [2.2 GPS](https://github.com/terrytaylorbonn/auxdrone/wiki/2.2-GPS)
    - [2.3 Video](https://github.com/terrytaylorbonn/auxdrone/wiki/2.3-Video)
    - [2.4 Carbon frame](https://github.com/terrytaylorbonn/auxdrone/wiki/2.4-Carbon-frame)
    - [2.5 Missions](https://github.com/terrytaylorbonn/auxdrone/wiki/2.5-Missions)
    - [2.6 Tuning (new)](https://github.com/terrytaylorbonn/auxdrone/wiki/2.6-Tuning)
    - [2.7 Post-crash rebuild](https://github.com/terrytaylorbonn/auxdrone/wiki/2.7-Post-crash-rebuild)
  - (3) [SBeeF405/BF (1b)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-3-SBeeF405-BF)
  - (4) [SBeeF405/AP (1c)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-4-SBeeF405-AP)
- EPIC 2 - [Build/fly Pixhawk drone](https://github.com/terrytaylorbonn/auxdrone/wiki/Epic-2-Build-and-fly-Pixhawk-drone)
  - (5) [Pix6c/PX4 (2a)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-5-Pix6c-PX4)
    - [5.0 Tech overviews (config files?)](https://github.com/terrytaylorbonn/auxdrone/wiki/5.0-Tech-overviews)
    - [5.1 MVP (first flight indoors)](https://github.com/terrytaylorbonn/auxdrone/wiki/5.1-Flight-1-indoor-test)
    - [5.2 GPS](https://github.com/terrytaylorbonn/auxdrone/wiki/5.2-Flight-2-GPS-flight-modes)
    - [5.3 Missions](https://github.com/terrytaylorbonn/auxdrone/wiki/5.3-Flight-3-Missions)
  - (6) [Pix6c/AP (2b)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-6-Pix6c-AP)
- EPIC 3 - [Add AI to Pixhawk drone](https://github.com/terrytaylorbonn/auxdrone/wiki/Epic-3-Add-AI-to-Pixhawk-drone)
  - (7) [AI cc + cam](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-7-AI-cc---cam)
    - [7.1 Nano](https://github.com/terrytaylorbonn/auxdrone/wiki/7.1-Nano)
    - [7.2 PI](https://github.com/terrytaylorbonn/auxdrone/wiki/7.2-PI)
  - (8) [AI CC+FW](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-8-AI-CC-FW)
    - (8a) [AI Nano PX4](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-8a-AI-Nano-PX4)
      - [8a.1 Connect/code](https://github.com/terrytaylorbonn/auxdrone/wiki/8a.1-Nano%E2%80%90PX4-connect-code)
      - [8a.2 Kitchen build/test](https://github.com/terrytaylorbonn/auxdrone/wiki/8a.2-Kitchen-build-test)
      - [8a.3 Field build/test](https://github.com/terrytaylorbonn/auxdrone/wiki/8a.3-Field-build-test)
    - (8b) [AI Nano AP](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-8b-AI-Nano-AP)
    - (8c) [AI PI PX4](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-8c-AI-PI-PX4)
    - (8d) [AI PI AP](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-8d-AI-PI-AP)
  - (9a) [SIH (frame+world sim)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-9-HITL)
    - [9.0 SIH NANO/PX4](https://github.com/terrytaylorbonn/auxdrone/wiki/9.0-SIH-NANO-PX4)
- EPIC 4 – [Basic Autonomy](https://github.com/terrytaylorbonn/auxdrone/wiki/Epic-4-Basic-autonomy)
  - (13) [CC AI (+ Mavlink) (2)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-13-AI-CC)
    - [13.2 AI PI5](https://github.com/terrytaylorbonn/auxdrone/wiki/13.2-AI-CC-PI5)
    - [13.3 AI PI4](https://github.com/terrytaylorbonn/auxdrone/wiki/13.3-AI-CC-PI4)
    - [13.4 AI Jetson (13.4b Orin) Nano](https://github.com/terrytaylorbonn/auxdrone/wiki/13.4-AI-CC-Jnano)
  - (11) [FC_Mavlink_API (via CC/GCS APIs) (5.3)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-11-FC-FW-APIs)
  - (13c) [CC autonomy algorithms](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-13c-CC-autonomy-algorithms)
- EPIC 5 – [Advanced Autonomy](https://github.com/terrytaylorbonn/auxdrone/wiki/Epic-5-Advanced-autonomy)
  - (20) [Kalman KK (+Python,vectornav)](https://github.com/terrytaylorbonn/auxdrone/wiki/20-Kalman-KK)
  - (14) [Firmware dev (5)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-14-FW-dev)
  - (22) [AI](https://github.com/terrytaylorbonn/auxdrone/wiki/22-AI)
    - (21) [CV](https://github.com/terrytaylorbonn/auxdrone/wiki/21-CV)
    - [13.1 AI Ubuntu](https://github.com/terrytaylorbonn/auxdrone/wiki/13.1-AI-CC-Ubuntu)
    - [13.5 AI STM](https://github.com/terrytaylorbonn/auxdrone/wiki/13.5-AI-CC-STM)
    - [13.6 AI study](https://github.com/terrytaylorbonn/auxdrone/wiki/13.6-AI-Study)
- EPIC 7 – [Mission platforms / special projects](https://github.com/terrytaylorbonn/auxdrone/wiki/Epic-7-Mission-platforms-and-special-projects)
  - (15) [Mission platforms (6b)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-15-Mission-platforms)
    - [15.1 AI Kamikadze](https://github.com/terrytaylorbonn/auxdrone/wiki/15.1-AI-Kamikadze) 24.1224
      - [Kalman tutorial (WIP)](https://github.com/terrytaylorbonn/auxdrone/wiki/Kalman-tutorial)
      - [PID](https://github.com/terrytaylorbonn/auxdrone/wiki/PID) (TODO)
  - (16) [Special projects (5.6,5.5)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-16-Special-projects)
- EPIC 8 – [PITS (Pie in the sky)](https://github.com/terrytaylorbonn/auxdrone/wiki/Epic-8-PITS-Pie-in-the-sky)
  - (12) [ROS (+ROSMAV)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-12-ROS)
  - (14b) [Matlab](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-14b-Matlab)
    - [9.3 HITL Matlab](https://github.com/terrytaylorbonn/auxdrone/wiki/9.3-HITL-Matlab)
    - [14b.1 (SITL/ROS PX4) Matlab UAV toolbox](https://github.com/terrytaylorbonn/auxdrone/wiki/14b.1-Matlab-UAV-toolbox)
    - [14b.2 (SITL PX4) Matlab AI sim](https://github.com/terrytaylorbonn/auxdrone/wiki/14b.2-Matlab-AI)
  - (9b) [HITL (frame+world sim)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-9-HITL)
    - [9.1 HITL PX4](https://github.com/terrytaylorbonn/auxdrone/wiki/9.1-HITL-PX4)
    - [9.2 HITL Ardupilot](https://github.com/terrytaylorbonn/auxdrone/wiki/9.2-HITL-AP) (TODO)
  - (10) (skip) [SITL (total sim) (1)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-10-SITL)
    - [10.1 SITL AP Core (SITL, Gaz, ROS)](https://github.com/terrytaylorbonn/auxdrone/wiki/10.1-SITL-core)
    - [10.2 SITL AP C++ mission as ROS node](https://github.com/terrytaylorbonn/auxdrone/wiki/10.2-SITL-cpp-mission-as-ROS-node)
    - [10.3 SITL AP AI Yolo obj recog](https://github.com/terrytaylorbonn/auxdrone/wiki/10.3-SITL-AI-yolo-obj-recog)
    - [10.4 SITL AP Lidar obj avoid](https://github.com/terrytaylorbonn/auxdrone/wiki/10.4-SITL-Lidar-obj-avoid)
    - [10.5 SITL AP Drone swarm](https://github.com/terrytaylorbonn/auxdrone/wiki/10.5-SITL-Swarm)
    - [10.6 SITL AP Flight planners](https://github.com/terrytaylorbonn/auxdrone/wiki/10.6-SITL-Flight-planners)
    - [10.7 SITL PX4 Core (SITL, Gaz, ROS)](https://github.com/terrytaylorbonn/auxdrone/wiki/10.7-SITL-PX4-core)


