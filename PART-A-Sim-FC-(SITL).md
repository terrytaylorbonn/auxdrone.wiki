The flight controller (FC) is a small computer that is the brains that keeps a quad copter in the air. The only control surfaces a copter has are the 4 rotors. A human can not flight such a complex aircraft. That's the job of the FC. 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/d4253f80-e237-4ec4-9edf-174bcb9dda8d)

*Above: The PixHawk flight controller (FC)*

You can create flight plans that contain simple text commands that tell the FC where to fly the drone.  That's convenient, but also dangerous if your plan has mistakes.  

The solution: Simulate. Part A describes the following:

- [Sim concepts](Sim-concepts). 

- [1 Sim all](1-Sim-all). Simulate all components of a sim world with a sim copter, sim camera, and sim CC. The sim copter has a sim flight controller (FC, often referred to as SITL (software in the loop)). This chapter describes the not so simple installation and configuration of a sim system on Ubuntu.

- [2 Real AI CC + camera](2-Real-AI-CC-&-camera).  A sim FC is good enough to simulate drone behavior, but the sim CC/camera are not. This chapter describes how to program AI object recognition on a real CC (Nvidia Jetson Nano or Raspberry PI4). 
​
- [3 Real CC flight commands -> Sim FC](3-Real-CC-flight-commands-&-sim-FC). Send flight commands from the real CC (Nano or PI4) to the sim copter (FC).

- [4 Flight plan -> Sim FC](4-Flight-plan-&-sim-FC). Use flight planning software (running on Ubuntu or Windows) to fly the sim copter (FC). And send flight commands from the real CC in response to AI output.
​

