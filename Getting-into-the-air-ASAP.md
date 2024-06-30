24.0630 (updated epic 3; 24.0626)

As a newcomer to the field, you probably want to get hands-on experience, to get your own AI drone in the air. ASAP (= about 9 weeks minimum).

This is the workflow:
- 1 Get a work laptop (optional)
- 2 Buy Work tools (constant activity)
- 3 Organize a work area
- 4 Train in flight Simulator
- 5 (Epic 1) Build/fly an FPV (small) drone (recommended before trying to build an AI drone)
- 6 (Epic 2) Build/fly a Pixhawk (large) drone
- 7 (Epic 3) Add AI to the Pixhawk drone 

*PS: Why do I use the word "Epic" above? Because if you dont have experience and are not careful, you can go down a rabbit hole or hit the wall (run into an error you cant solve). So those first 3 epics are each a big deal, and a major accomplishment for any newbie.*


#### 1 Get a work laptop (optional)

You need
- Win11 and Ubuntu machine (I have been working on a Windows 11 i3 with 8GB ram and an i7 Ubuntu with 32GB). 
- Possibly a laptop just for working on drones if you are concerned about installing unsigned software (some of the required open source software is not signed, meaning there is no security certificate chain to a root certificate that guarantees who the author is; this is a security risk, albeit minor in this case)

#### 2 Buy required work tools 

- The [shopping list](Shopping-list) lists everything I bought in the first 6 months working on drones. I am not a fan of Amazon.com, but its indespensable for getting what you need. I spent total about $2500 for all the things I needed. HOWEVER, you could do epics 1-3 for $1500 (I bought a lot of stuff that I did not need later).
- You will need to buy stuff like solder gun, hex screwdrivers, shrink wrap, etc. If you are a newbie, you will need lots of little tools. If you are missing one small thing, then you need to order from Amazon.
- Consider Amazon prime, because you will often need something ASAP. I often made $10 orders, so the $15 monthly Prime membership was worth it. 

*Below: Just a small portion of my Amazon purchases*

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/90e4d75d-3f38-453e-b080-639dc2c6dd8b)


#### 3 Organize a work area 

You need space. Clean space. If you lose one little component, you might not be able to make progress, and buying that component might not be that easy (especially if you dont have Amazone prime). **Most major parts are delivered without a single extra screw, bolt, nut, or jumper.**

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/9f3d8b5d-1102-406c-bd22-996c888ebc67)

#### 4 (Epic 1) Train in flight simulator

- Train to fly a drone in an [FPV simulator](https://github.com/terrytaylorbonn/auxdrone/wiki/FPV-simulators). Flying an FPV drone is like learning to ride a bike without training wheels. Its highly advised to spend at least 10 hours (over the span of a week) flying simulation before trying to fly your drone. The most difficult part is acquiring the instincts for how to move the RC sticks. 

I damaaged my FPV because I was flying on wet ground. I had the terrible habit of always adding throttle whenever I was losing control of the copter. When the copter got too high and too close to some trees, I panicked and moved the throttle to 0. But I forgot to disarm the engines (I was always getting my switches mixed up). The copter hit the ground, flipped over, and the props started cutting wet grass. After taking the copter apart and cleaning it up, reassembling it, I discovered that the ESC (motor driver) was shot. $50 minimum to replace. This could have been avoided had I trained more on the simulator. 

The simulator does not have to be perfect. What you need are the instincts for how to move the sticks. 

*Below: Mowing wet grass with a drone, the RC (with sticks and switches), and simulator (with stick positions shown)*

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b1b8a7e5-2ffa-4436-934b-1a067cd9fe55)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/fc22d19b-514a-42cb-961e-820b78429bd5) ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a040be1f-9538-4104-82db-4f02fd75139e)

<!-- 
- 0b (0) Glance overview the [Reference](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-7-Reference)
  - [Shopping list](https://github.com/terrytaylorbonn/auxdrone/wiki/Shopping-list). You will need Amazon (I hate having to support Amazon myself).
  - [Tech overviews](https://github.com/terrytaylorbonn/auxdrone/wiki/7a-Tech-notes). Explanation (practical, detailed) of the tech details behind copter aspects.
  - [Config files](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-7-Config-files). Something that no youtube experts ever share. 
-->

#### 5 (Epic 1) Build/fly an FPV (small) drone (recommended before trying to build an AI drone)

- Buy the components (and required tools) for platform 1 (SBeeF405) in the [shopping list](https://github.com/terrytaylorbonn/auxdrone/wiki/Shopping-list).
- Build and fly the FPV copter as described in part [(2) SBeeF405/INAV (1a)](Part-2-SBeeF405-INAV).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/aa087f2c-2356-40e7-ac70-a4575960eff3)

<!-- An FPV drone is great. You can fly free style, do acrobatics, and record videos. So you might want to stop at this point and focus on FPV development. -->


#### 6 (Epic 2) Build/fly a Pixhawk (large) drone

Building/flying the FPV drone is a great (and required) first step, but...
You cant put AI on the FPV drone:
- Its too small for the extra required AI components (companion computer (Jetson nano), Nano battery and camera; see screenshot at the bottom of this page).
- FPV firmware does not have the required APIs (software such as Mavlink, Mavsdk, etc) for an AI copter.


A Pixhawk drone has the 
- Extra lifting capacity
- Required FC (flight controller) functionality to support AI

You need to 
- Buy the components (and required tools) for the Pixhawk 6c X-500 platform (see the [shopping list](Shopping-list)).
- Build/fly the copter as describes in part [(5) Pix6c/PX4 (2a)](Part-5-Pix6c-PX4). 

*Below: The FPV drone (small) and Pixhawk drone (large, for AI)*

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/3c1ccb9e-d28c-4d17-9590-0a02e960fc87)



#### 7 (Epic 3) Add AI to the Pixhawk drone (24.0630)


##### Configure the Nano as described in [7.1 Nano](https://github.com/terrytaylorbonn/auxdrone/wiki/7.1-Nano).
  - Buy the required components
  - Jetson nano companion computer (CC) (install software components)
  - Camera
  - AI obj recog


##### Configure AI for the Nano-PX4 combination
- [8a.1 Connect/code](https://github.com/terrytaylorbonn/auxdrone/wiki/8a.1-Nano%E2%80%90PX4-connect-code)
- [8a.2 Kitchen build/test](https://github.com/terrytaylorbonn/auxdrone/wiki/8a.2-Kitchen-build-test)
- [8a.3 Field build/test](https://github.com/terrytaylorbonn/auxdrone/wiki/8a.3-Field-build-test)


*Below: The Pixhawk drone with (blue) Jetson Nano dev board, (green) Nano battery, and (red) Logitech 920s camera.*

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e0fa33ca-922a-4add-9f28-a12686c0dc5c)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a7b99ded-85f6-46a9-a306-13c13c97ce1c)


In this [video](https://drive.google.com/file/d/1-6VjV4IWqmLufwK3L3T3u-JGvlRBZUGo/view?usp=drive_link) (note the loud motor noise from the struggle to keep all that extra weight in the air) I put the copter into loiter (hold) mode and then walked around in front of the camera... the nano AI recognized me as human, and put the copter into land mode (it overrode the loiter mode). Just a 10 second video, but a big deal for me. :)

My first test flight AI object recog with this Pixhawk PX4 copter, and it worked. I am having great luck with this copter. 

Note: I did not use a laptop. I just brought the copter to the field, powered on and tested. 




<!-- ########################################################################################

#### 7 (Epic 3) Add AI to the Pixhawk drone

- Buy the required components
- Follow the directions in part [(7) AI JNano (7.2)](Part-7-AI-Jnano) to add AI components 
  - Jetson nano companion computer (CC) (install software components)
  - Camera
  - Battery for the Nano

*Below: The Pixhawk drone with (blue) Jetson Nano dev board, (green) Nano battery, and (red) Logitech 920s camera.*

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e0fa33ca-922a-4add-9f28-a12686c0dc5c)




![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a7b99ded-85f6-46a9-a306-13c13c97ce1c)

[7.2.2 Flight build test in outdoors](https://github.com/terrytaylorbonn/auxdrone/wiki/7.2.2-Pix6c-PX4-AI-JNano-flight-build-test-in-outdoors)

In this [video](https://drive.google.com/file/d/1-6VjV4IWqmLufwK3L3T3u-JGvlRBZUGo/view?usp=drive_link) (note the loud motor noise from the struggle to keep all that extra weight in the air) I put the copter into loiter (hold) mode and then walked around in front of the camera... the nano AI recognized me as human, and put the copter into land mode (it overrode the loiter mode). Just a 10 second video, but a big deal for me. :)

My first test flight AI object recog with this Pixhawk PX4 copter, and it worked. I am having great luck with this copter. 

Note: I did not use a laptop. I just brought the copter to the field, powered on and tested. 



-->








<!-- ==========================================================================================
==================================================================================================


OLD 24.0528 - 4 Follow the directions in (WIP) [part "5 Platform 3: Pixhawk6c/PX4 with AI"](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-5-Mission-platform-build) to add AI components (a companion computer and extra software components).  -->


<!--

### PS: Then what?

(8) [FC HITL (sim) (3)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-3-Real-FC-HITL)

[3.1 HITL PX4](https://github.com/terrytaylorbonn/auxdrone/wiki/3.1-HITL-PX4) 24.0320
xx[3.2 HITL Ardupilot](https://github.com/terrytaylorbonn/auxdrone/wiki/3.2-HITL-Ardupilot)
[3.3 HITL Matlab](https://github.com/terrytaylorbonn/auxdrone/wiki/3.3-HITL-Matlab)
(9) [Total simulation (1)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-1-Total-simulation)

[1.1 Sim AP Core (SITL, Gaz, ROS)](https://github.com/terrytaylorbonn/auxdrone/wiki/1.1-Sim-AP-core)
[1.2 Sim AP C++ mission as ROS node](https://github.com/terrytaylorbonn/auxdrone/wiki/1.2-Sim-AP-cpp-mission-as-ROS-node)
[1.3a Sim AP AI Yolo obj recog](https://github.com/terrytaylorbonn/auxdrone/wiki/1.3a-Sim-AP-AI-yolo-obj-recog)
[1.3b Sim AP Lidar obj avoid](https://github.com/terrytaylorbonn/auxdrone/wiki/1.3b-Sim-AP-lidar-obj-avoid)
[1.4 Sim AP Drone swarm](https://github.com/terrytaylorbonn/auxdrone/wiki/1.4-Sim-AP-swarm)
[1.5 Sim AP Flight planners](https://github.com/terrytaylorbonn/auxdrone/wiki/1.5-Sim-AP-flight-planners)
[1.6 Sim PX4 Core (SITL, Gaz, ROS)](https://github.com/terrytaylorbonn/auxdrone/wiki/1.6-Sim-PX4-core) 24.0219
[1.7 Sim PX4 Matlab UAV toolbox](https://github.com/terrytaylorbonn/auxdrone/wiki/1.7-Sim-PX4-Matlab-UAV-toolbox) 24.0222
[1.8 Sim PX4 Matlab AI sim](https://github.com/terrytaylorbonn/auxdrone/wiki/1.8-Sim-Matlab-AI) 24.0225
(10) [Firmware/APIs (5)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-5-Firmware-ROS-dev)

[5.1 STM32 tools](https://github.com/terrytaylorbonn/auxdrone/wiki/5.1-STM32-tools)
[5.2 FC firmware dev](https://github.com/terrytaylorbonn/auxdrone/wiki/5.2-FC-firmware-dev) 24.0512
[4.4 Firmware build](https://github.com/terrytaylorbonn/auxdrone/wiki/4.4-Firmware-build)
[5.3 FC firmware APIs](https://github.com/terrytaylorbonn/auxdrone/wiki/5.3-FC-firmware-APIs)
(11) [ROS ecosystem](https://github.com/terrytaylorbonn/auxdrone/wiki/5.4-ROS)

(all ROS stuff)
(12) [CC AI (2)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-2-Real-AI-HW)

[2.1 AI Ubuntu](https://github.com/terrytaylorbonn/auxdrone/wiki/2.1-AI-Ubuntu)
[2.2 AI PI4](https://github.com/terrytaylorbonn/auxdrone/wiki/2.2-AI-PI4)
[2.3 AI Jetson Nano](https://github.com/terrytaylorbonn/auxdrone/wiki/2.3-AI-Jetson-Nano)
[2.4 AI STM](https://github.com/terrytaylorbonn/auxdrone/wiki/2.4-AI-STM) 24.0430
[2.5 AI study](https://github.com/terrytaylorbonn/auxdrone/wiki/2.5-AI-study)
EPIC 4 - Advanced platforms

(13) [Mission platforms (6b)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-6b-Mission-platforms) 24.0508

[6b.0a (FPV) Minefield mapping](https://github.com/terrytaylorbonn/auxdrone/wiki/6b.0a-Minefield-mapping)
[6b.0b (FPV) Stealth drone (burst comms)](https://github.com/terrytaylorbonn/auxdrone/wiki/6b.0b-Stealth-drone-burst-comms)
[6b.1 (AI) Mine clearance](https://github.com/terrytaylorbonn/auxdrone/wiki/6b.1-Mine-clearance)
[6b.2 (AI) Target lockon](https://github.com/terrytaylorbonn/auxdrone/wiki/6b.2-Target-lockon)
(14) [Special projects](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-X-Special-projects) 24.0602

[X.6 Stealth (wired comms)](https://github.com/terrytaylorbonn/auxdrone/wiki/5.6-Stealth) (crsf arduino)
[5.5 TxRx dev](https://github.com/terrytaylorbonn/auxdrone/wiki/5.5-TxRx-dev) 24.0512
[X.2 ESP32 Radar](https://github.com/terrytaylorbonn/auxdrone/wiki/X.2-ESP32-Radar)
[X.3 OFlow, lidar, rangefinder](https://github.com/terrytaylorbonn/auxdrone/wiki/X.3-Optical-flow-lidar-range-finder)



#### Caution

1. Always wear safety glass when near a copter with rotors and a battery.<br>
2. Be careful with batteries. Don't leave a charging battery unattended.<br>
3. You will run into this a few times while installing various drone dev SW. You might not want to use your online banking PC for drone dev.<br>
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/55d148e7-4a0e-49b4-8dbb-bc64ab81133c)


<details>
  <summary><h2>A short history of ZiptieAI<h2/></summary>
<br>

This section describes why I built ZiptieAI (and later added FFFF). 
Its basically a short history of my start (late 2023 to the present) with AI + drones.

### 1 How and why I got into the chaotic quadcopter world

I had a full-time job with an AI company in the defense sector (the company managed AI projects; I was not directly involved in AI development). Then Biden decided that although I had natural "immunity" (whatever than means for corona viruses) and I was working 100% remote, I was a threat to others. So I was forced out of my job (I chose not to take the experimental mRNA injections). 5 weeks after I lost my job, Biden held his SOU address in Congress with no distancing and no masks.   

After this I had several 6-month contract jobs (they were all extended). But none of these contracts turned into full-time jobs. The last one ended after the VC money dried up. 

I needed a change. A restart.
A new career path (at my age).  
I wandered around (the internet) a few months doing various tech demos and finally decided on AI. I spent a few months doing hand-on examples ([2.5 AI study](https://github.com/terrytaylorbonn/auxdrone/wiki/2.5-AI-study)).
Then somehow I made my way to drones and AI. 
This seemed like an ideal way to brush up on 
- C, C++, python, linux and 
- Documentation tools

And (most importantly) start my own long term project (career change).
I expected drones to be easy. Simple. After all the experts all made it sound that way. 
And it was OPEN SOURCE! :)


### 2 First step: Simulate everything on the drone first

I thought
- Simulate ([1 Total simulation](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-1-Total-simulation)). I initially focused on simulation for one reason because the only big-picture step-by-step intro was from [Intelligent Quads](https://www.youtube.com/watch?v=AP1UC0DlIrE&t=16s). The videos weres 5 years old. It was a major effort to get the examples running. I also had the impression from the comments that only a few people had actually done the demos (I did the entire series with a few exceptions at least 4 times; see my version of his original demo at [1 Total simulation](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-1-Total-simulation) 1.1-1.4).
- Get AI working in simulation.
- Then **buy a drone kit, spend a few days putting it together, plop on the AI, and off we go!**.

Was I really that naive? :) 

### 3 Then test the AI on real HW

[2 Real AI HW](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-2-Real-AI-HW) sections 2.1-2.4.

### 4 Then test the real (not sim) copter flight controller (FC) with HITL ("hardware in the loop")

[3 Real FC HITL](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-3-Real-FC-HITL)

HITL is good for verifying CC flight commands to FC.
Which I, from what I read, was important.
And in a way it is.
But it too complicated, and really only important for complex projects.

HITL was interesting. But enough of this sim nonsense. I need to get something flying. Something real.

### 5 First drone: Ardupilot kit (X500)
- I wanted more control.
- I wanted to understand construction.
- I was led to believe it would be easy (yea, right; I first went with the Holybro X-500 which Holybro said would only take 15 mins to assemble; minimal bare bones instructions)

### 6 I planned ZiptieAI around the above misconceptions

- Ardupilot (the much heralded open source firmware for the x500 drone) is utter open source chaos.
- After working on the x500 for weeks
  - Motors would not start (I also tried Ardupilot on my FPV... same problem; I know the problem is a simple one, but in the rabbit-hole world of Ardupilot finding that problem could take a while).
  - Experts? Help? I had always read that Ardupilot had a great helpful community.
    - Nowhere could I find detailed accurate complete setup info (like for the Intelligent Quads simulation).
    - The experts told me to read some crap docs that only confused me more.
    - The tools (like the ridiculous Mission Planner) were a hodgepodge of functionality and confusion.

### 7 Started to feel like I was suckered

I saw 2 videos in April 2024 that made a big impression on me.
- An top Ardupilot expert noticed at some drone port that some people were having a "terrible time" getting their drone to fly. He talked them, understood the problem, and went home and programmed a fix. He then posted the (very high quality) step-by-step video in Youtube. I was able to replicate 100% what he did. The problem? He never posted anything in the docs (that I could find) about the existence of the video or about the steps involved. That's when I realized that Ardupilot's supposed open source availability to all users was a scam. In reality its like an old boys club, where only the insiders have the really critical info.
- Joshua Bardwell showed how to put together the x500 [FPV pilot tries Pixhawk for the first time // Introduction to Ardupilot](https://www.youtube.com/watch?v=LKpMfl6EHOQ&t=169s). He is one of the great experts, and he helped me immensely. But I found the video very interesting in 2 ways
  - "I am out of my comfort zone!" when he ran into problems in the chaotic Ardupilot world. Wow, an honest video about these problems. 
  - He left out some very critical details (then again, this video is about an FPV expert trying Pixhawk, not a step-by-step tutorial). Lets just say its quite probable that he had a lot of help that he did not mention in the video (these drone videos are his day job).

I started to realize that probably a rather large percentage of those that start in this field give up (they simply disappear without a trace, with no warning to others). 

### 8 Switching gears

I discovered slowly some good youtube videos for getting started with other types of drone platforms and firmware.

#### 8.1 Betaflight (BF)
I started working for an NGO active in Ukraine that wanted a FPV drone. I started using BF. 
- Wow! Professional quality tools and docs. None of this Ardupilot "we are great because our "community" controls the source", but just good corporate teamwork and engineering.
- I got the FPV "in the air" (on my kitchen flight test table) quickly.

Great. Except that BF did not have some of the functionality of Ardupilot we really needed.

#### 8.2 Ardupilot on FPV (installed, but the same motor problem)
After having the same motor problem with AP on the FPV
- The Ardupilot experts tell me to read some ridiculosu garbage docs.
- I can't get a param file anywhere. The ~1000 parameters are stored in the FPV FC (flight controller) and are the real core settings that are created using tools such as Mission Planner. I think that's where my problem, somewhere in those ~1000 parameters. But none of the Youtube demos and Ardupilot docs ever included example parameters files! I am missing something here?

#### 8.3 Switched to PX4 and the x500 works!
- I should have started with PX4. But I constantly read that Ardupilot has much better support and an active community. Sorry, but the best support is good design, good docs, and stuff that just works.
- PX4 is open source, but industry supported. Thats the way to go.
- Ardupilot (as I understand) wanted no industry ownership. No owners, noone maintains usability, and the Ardupilot gods think that makes Ardupilot accessible.

So much better. But still the chaotic Pixhawk world. If only we had the usability of BF with the functionality of PX4.

#### 8.4 INAV
I don't remember exactly how I found INAV, but seems like what I was looking for.
- Its kind of like BF, but with some things that PX4 (and Ardupilot) have.

### 9 Slowly putting all the pieces together

So I started making some progress. And I started to realize that part of the solution to all these challenges is the "SpaceX school of drone dev". Rather than trying to get everything perfect for that first liftoff, you just start ziptie'ing together whatever you can get working ASAP and test. If one thing doesn't work, then try another option. If you hit the wall, go around it. And document, document, document (I have no doubt SpaceX pays great attention to real documentation). 

Basically the same philosophy of ZiptieAI, applied not only to the peripherals and payload of the drone, but also the core drone components (the FC and the firmware). I had to reorganize the wiki yet again after understanding all of the above.

### 10 Quality STM32 tools (for use with drones)

[5.1 STM32 tools](https://github.com/terrytaylorbonn/auxdrone/wiki/5.1-STM32-tools) renewed my faith in the hobby drone world. 
- Quality products and documentation. And this is the core of the FC's (I used).
- Using STM32 tools allows you to avoid open source or Chinese tools.

For a real mission build, you need to understand the tools available. I collected these together in part [5 Mission platform build](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-5-Mission-platform-build).

### 11 Mission platforms (future)

Part [6 Mission platforms](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-6-Mission-platforms) will (hopefully) cover my realistic future ziptie builds for specific missions.

### 12 If I knew then what I know now

The quadcopter world is chaotic. Building your first quad with no assistance is not fun. The big picture docs are very few (that's one reason why I created ZiptieAI). You think you finally found a great step-by-step tutorial that leaves you lost half-way through. The Youtubers make videos that avoid difficult subjects. No numbered steps (and every step matters). And rabbit hole directions, like "oh yes, you can also do this.. for other options see the link... only do this if you want to ...". 

How I would have done things differently:
- Get something into the air ASAP (do the AI later).
- But I never found a good "quick start for drones), so the best bet is joining a local drone club to get help.
- Don't expect to make quick drone progress. 

How I would do things differently now:
- Follow the ZiptieAI directions (when they are finished)! 

*You can contact me @ ziptieai@gmai.com.*

-->















