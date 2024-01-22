The Gdrive document 0_concepts_.docx (draft) explains the concepts (as I understand them) for the AI drone project. 

Below is a good diagram from Intelligent Quads. Some college developer put that great site together. Far from perfect, but far better than anything else I could find. I added the red lines.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/aeba9d4b-51f5-4360-9c67-d98bfb9d2d26)

- (1) Sim world (Gazebo) that includes
  - Sim external world (air, sun, land, objects). Gazebo takes care of all the physics simulation involving copter movement in air in response to rotor speed (for copter flight, this is not so important, so I avoid Gazebo for simpler options when possible).
  - Sim copter “model” (shell of a copter without FC).

- (2) Sim FC running “Ardupilot” software (started using the SITL command).  
  - Connects to Sim copter (1) Gazebo Ardupilot plugin on 9003/9004 (PWM output, Mavlink sensor input).
  - Sim FC receives simple mavlink commands (from Mavproxy) and sensor input (9004),
  - and from that computes output PWM (9003) to 4 copter rotors to actually fly the copter
  - (if no commands, the Sim FC keeps the totally human-unflyable copter steady in air using GPS and other sensors).

- (3) Sim CC for simulation has 2 main functions:
  - Platform for ROS server (started using ros launch). ROS server implements ROS messaging between add-on components like cameras, lidar  (the messaging between FC and low level copter components is via more primitive Mavlink protocol, which is not able to handle the kind of messaging from more newer advanced components like cameras and lidar).
  - Platform that runs the C++/Python programs that receive sensor input and send flight commands to the FC
(for autonmous flight where the CC acts as an autopilot).

- GC (ground control) SW (runs on PC) that is used to create a flight plan. The flight plan sends the series of Mavlink commands required to complete the flight plan. (But I think, unlike the C++/Python autopilot programs, does not take into account input from the sim world?).

