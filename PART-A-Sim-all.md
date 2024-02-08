In this part all components are simulated (including the world). 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/d4253f80-e237-4ec4-9edf-174bcb9dda8d)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5ffc316c-828b-4135-93e6-1d3e5b19c167)



*Above: The PixHawk flight controller (FC) (left) and the simulated FC (SITL) (center in purple, right in black)*

The flight controller (FC) is a small computer that is the brains that keeps a quad copter in the air. The only control surfaces a copter has are the 4 rotors. A human can not fly such a complex aircraft. That's the job of the FC. 

You can create flight plans that contain simple text commands that tell the FC where to fly the drone.  That's convenient, but also dangerous if your plan has mistakes. The solution: Simulate the copter.  

But you may not have any components when you first start. You have no idea what you want to do. The solution: Simulate all the components. Include the world the sim copter flies in.

Part A describes the following:

- [Sim all concepts](Sim-concepts)
- [1 Sim all P1 core](1-Sim-all-P1-core)
- [1 Sim all P2 ROS node mission](1-Sim-all-P2-ROS-node-mission)
- [1 Sim all P3 AI autonomous](1-Sim-P3-AI-autonmous)
- [1 Sim all P4 other](1-Sim-all-P4-other)


