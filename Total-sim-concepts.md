The Gdrive document [_concepts.docx](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm) (draft) explains the concepts for the AI drone project in more detail. 

The drone flight controller (FC) controls flight only changing rotor speeds (those are the only control surfaces). MavLink commands are sent to the FC that specify the required flight action (speed, fly to a location, land, etc).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7f733a7f-a91b-4e9b-931c-f3b6fde6d2fd)

But doing that is quite complicated, and performed by flight controller (FC).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/c8535d72-494e-4978-8c54-1ec0492fefa2)

The copter can have a lot of components. 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/251c3960-2114-4b78-9d63-c2bd5de1c9c9)

You can simulate (to a certain degree of accuracy) all of the components. Below shows the program that simulates the FC.
The flight controller (FC) is a small computer that is the brains that keeps a quad copter in the air. The only control surfaces a copter has are the 4 rotors. A human can not fly such a complex aircraft. That's the job of the FC. 

You can create flight plans that contain simple text commands that tell the FC where to fly the drone.  That's convenient, but also dangerous if your plan has mistakes. The solution: Simulate the copter.  This is great when you have no idea what you want to build, or want to test without flying. 



![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b61bc70c-ea03-48eb-95bf-23a32a96eb34)

This diagram shows all the components of the first drop I simulated (and described in this part).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b57d64ea-a7c2-426d-bd97-8603895636be)

The following 2 images attempt to show how all the sim components communicate (ports).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5d040a29-e368-4514-8b20-35ee888bd8c8)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a897d3f4-f198-4aaa-a22d-9ac102c199ba)


I started with an outdated 4-year-old Youtube demo series that was missing a few critical details, and after a few weeks had it all up and running and documented in detail (I could not find a better example of the entired simulation process). My steps are very reproducible (you can do this no problem if you follow the 100+ numbered steps in the .docx carefully).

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

33333333333333333333333333333333333333333333333333333333333333333333333333333


("Partial simulation concepts")

Previously we ran simulation of everything. A sim camera on a sim copter recognizes a sim person and tells the copter to land near the person (search and rescue). All this in a sim world.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/614442e2-64d1-46b3-822a-e2a28c1041ac)


Such sim all is vital because it can verify the control SW on the sim companion computer (CC) that runs the mission. Note that although the sim copter is not an accurate representation of the real copter I plan to use, that (strangely enough) is not a problem.  Quadcopters are impossible for a human to fly (the only control surfaces are the blades of the 4 motors), so the FC (flight controller) does all the work. To fly the copter just requires simple Mavlink protocol commands (“go forward 5m”).  The copter maintains position using GPS/INS. You just send the commands, and the FC does the rest. So, any real-world copter is going to behave almost exactly as the sim copter. 

But sim all has a big shortcoming. The sim camera and the sim CC that does the sim object recognition are probably not accurate representations of the actual CC (below left shows my Nano) and camera (PI camera below right).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/6eb552b7-31b9-4ab6-874a-89732ef55fff)

The solution is “partial” simulation shown in the diagram below:
  1 A real PI camera sends video to the real Nano.
  2 The real Nano (or PI4) performs object recognition.
  3 The sim drone (SITL running on Ubuntu PC) sends sim sensor data (UDP) to the mission software program (on the Nano). 
  4 The mission program running on the Nano sends flight control commands (TCP) to the sim drone.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/782d0ced-59a9-491b-8e22-466ecb2b3fb1)


This setup verifies that the mission program (Pymavlink) correctly (and safely) operates the drone before doing an actual flight.
I have never read anything about doing this kind of “hybrid” sim, so I’m not sure it will work.

Below is my planned implementation of the above sim setup.
The sim drone flies in an empty sim world (upper left) with no sim person (crossed out). 
A real toy person (or just a picture) is placed in front of the real PI camera (right).
The real CC Nano (middle red circle) recognizes the real person and 
sends a command to the sim FC (lower left) to land the sim copter (in the sim world).
This is a very simple test of the basic functionality.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b1e3ad59-1e0b-4007-b4e4-f10a63a2cafd)

The following shows a test on 24.0111 where the real Nano and the sim world connected via UDP/TCP. 
- Green circle: Jetson nano dev kit (companion computer).
- Orange square: Nano screen, upper left code, right run, lower UDP sensor info previously from sim (SITL).
- Pink square: Shows gazebo sim running on SITL ubuntu pc (right). 
- Pink circle: Sim drone. this did not work because requires ROS, and I did not set it up (intentionally to see if required).
- Big blue square: Sim computer.
- Small blue square: Sim FC with Mav proxy.
- Blue circle: Mav proxy console. This shows enough sim info to verify without needing gazebo (Gazebo and ROS are quite big and complex to install).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/497572bd-1ec9-41cb-a487-a02f9ca5ffad)


