## Goals

Goal #1: Run various AI algorithms on a real Nvidia Jetson Nano or PI4 ([2 Real AI CC + camera](2-Real-AI-CC-&-camera)).
Why this is the primary goal:
- I believe the focus in the future will be on (semi-) autonomous drones. 
- The drone aircraft will more and more become a carrier for intelligence (like the big-time military drones). 
- Such intelligent drones will become more lethal (Elbit Lanius https://www.youtube.com/watch?v=G7yIzY1BxuI).
- AI (object recognition) is what really interests me personally.  
- Small AI packages (that can fit on a small drone) are rapidly gaining capability
- There are so many people who know how to build a flying FPV drone. 

Below: PI camera, logi920s, PI4, Nano 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/fab53696-0d04-4130-9731-0db1e93a1393)

Goal #2: Based on the AI output, send flight commands ([3 Real CC flight commands -> Sim FC](3-Real-CC-flight-commands-&-sim-FC)) to a sim drone following a flight plan in a sim world ([4 Flight plan -> Sim FC](4-Flight-plan-&-sim-FC))

Goal #3: Build ([5 Drone build](5-Drone-build)) and "fly-by-AI" ([6 Real CC flight commands -> Real FC (autonomous flight)](6-Real-CC-flight-commands-Real-FC)) real drone (Holybro X500).

Note: I am using the Nvidia Jetson Nano (devkit $160) and the PI4 ($30) as the CC. Both are quite old models (4 years or more). I knew there would be problems when I got them, but I wanted to keep costs down on my first try. I will probably switch to Nvidia Orin Nano (devkit $500) and PI5 ($100) in the near future. There are lot of driver issues with the older models (the Jetson Nano camera drivers have been a major issue).

## Progress

24.0120 I have an implementation of [Part A](PART-A-Sim-FC-(SITL)) that implements basic simulated autonomous flight using 
- Sim FC (SITL),
- PI4, 
- openCV Haarcascades, 
- Logitech 920s camera

Details (newest first) 

- (next few days) Do [2 Real AI CC + camera](https://github.com/terrytaylorbonn/auxdrone/wiki/2-Real-AI-CC-Sim-FC) using Nvidia Jetson Nano and openCV. I almost had this running a week ago, but after upgrading Jetson version the camera drivers (for TensorFlow) did not work. Need to reinstall SDCard OS and start over.   
- 24.0119 Completed [2 Real AI CC + camera](https://github.com/terrytaylorbonn/auxdrone/wiki/2-Real-AI-CC-Sim-FC) with 
  - PI4 running openCV
  - Logi 920s camera
- 24.0111 Flight control with QGC and Mission Planner (ongoing tasks) [4-Flight-plan-Sim-FC](https://github.com/terrytaylorbonn/auxdrone/wiki/4-Flight-plan-Sim-FC).
- 23.1217 Completed [1 Sim all](https://github.com/terrytaylorbonn/auxdrone/wiki/1-Sim-all)




