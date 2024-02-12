("Total simulation concepts") (this is very draft)

The Gdrive document 0_concepts_.docx (draft) explains the concepts for the AI drone project in more detail. 

Basically you have a drone that remain stable and move around in the air by only changing rotor speeds (that's quite an accomplishment if you think about it).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7f733a7f-a91b-4e9b-931c-f3b6fde6d2fd)

But doing that is quite complicated, and performed by flight controller (FC).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/c8535d72-494e-4978-8c54-1ec0492fefa2)

The copter can have a lot of components. 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/251c3960-2114-4b78-9d63-c2bd5de1c9c9)

You can simulate (to a certain degree of accuracy) all of the components. Below shows the program that simulates the FC.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b61bc70c-ea03-48eb-95bf-23a32a96eb34)





![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b57d64ea-a7c2-426d-bd97-8603895636be)


I started with an outdated 4-year-old Youtube demo series that was missing a few critical details, and after a few weeks had it all up and running and documented in detail (I could not find a better example of the entired simulation process). My steps are very reproducible (you can do this no problem if you follow the 100+ numbered steps in the .docx carefully).


Below is a good diagram from Intelligent Quads. A college student put that great site together. The best overall presentation of the drone ecosystem that  I could find. I added the red lines.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/aeba9d4b-51f5-4360-9c67-d98bfb9d2d26)

- (1) Sim world (Gazebo) that includes
  - Sim external world (air, sun, land, objects). Gazebo takes care of all the physics simulation involving copter movement in air in response to rotor speed (for copter flight, this is not so important, so I avoid Gazebo for simpler options when possible).
  - Sim copter “model” (shell of a copter without FC).

- (2) Sim FC (SITL) running “Ardupilot” software.  
  - Connects to the (1) sim copter in Gazebo.
  - Receives mavlink commands (where to fly) and sensor input (position, speed, orientation).
  - Computes the required outputs to the 4 copter rotors to fly the copter.

- (3) Sim CC has 2 main functions:
  - Platform that runs the C++/Python programs that receive sensor (camera) input and perform AI
  - Sends the required flight commands to the FC (thus autonomous flight where the CC acts as an autopilot**).
  - Platform for the ROS server that implements messaging between add-on components like cameras, lidar (a simpler protocol than MavLink, but its yet another component that requires install and configuration).

- (4) GCS (ground control software that runs on PC) creates the flight plan that is uploaded to the FC (the copter follows this flight plan unless instructed (for example, by the CC) to do otherwise.

** The FC firmware program (an autopilot) that actually flies the copter only by changing rotor speed (a complex task) is called "Ardupilot" ("Ardu" = Arduino, the platform that ran the initial versions of the autopilot). Note that the GCS (creates the flight plan that the FC implements) and the CC (sends flight commands to the FC) are also "autopilots", but they never referred to as such in any Ardupilot docs. I [personally found this to be very confusing.

xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx


![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/d4253f80-e237-4ec4-9edf-174bcb9dda8d)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5ffc316c-828b-4135-93e6-1d3e5b19c167)



*Above: The PixHawk flight controller (FC) (left) and the simulated FC (SITL) (center in purple, right in black)*



![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4e31b5a4-3ab4-4e0d-9ff0-30fc0bf72317)
https://ardupilot.org/dev/docs/mavlink-basics.html (mission planner on left)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/43b70bfe-3c1f-4247-9a0b-8465ff911960)

The flight controller (FC) is a small computer that is the brains that keeps a quad copter in the air. The only control surfaces a copter has are the 4 rotors. A human can not fly such a complex aircraft. That's the job of the FC. 

You can create flight plans that contain simple text commands that tell the FC where to fly the drone.  That's convenient, but also dangerous if your plan has mistakes. The solution: Simulate the copter.  

But you may not have any components when you first start. You have no idea what you want to do. The solution: Simulate all the components. Include the world the sim copter flies in.

