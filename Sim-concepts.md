The Gdrive document 0_concepts_.docx (draft) explains the concepts (as I understand them) for the AI drone project. 


![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4d5a0780-e81a-477a-a30a-84d530db0447)

●	(1) Sim world (Gazebo) that includes
o	Sim external world (air, sun, land, objects)
o	Sim copter “model” (shell of a copter without FC)
o	Gazebo takes care of all the physics simulation involving copter movement in air in response to rotor speed.

●	(2) Sim FC running “Ardupilot” software (started using the SITL command).  
Connects to Sim copter (1) Gazebo Ardupilot plugin on 9003/9004 (PWM output, Mavlink sensor input).
Sim FC receives simple mavlink commands (from Mavproxy) and sensor input (9004),
and from that computes output PWM (9003) to 4 copter rotors to actually fly the copter
(if no commands, the Sim FC keeps the totally human-unflyable copter steady in air using GPS and other sensors).

●	(3) Sim CC for simulation has 2 main functions:
o	Platform for ROS server (started using ros launch).
ROS server implements ROS messaging between add-on components like cameras, lidar 
(the messaging between FC and low level copter components is via more primitive Mavlink protocol,
which is not able to handle the kind of messaging from more newer advanced components like cameras and lidar).
o	Platform that runs the C++/Python programs that receive sensor input and send flight commands to the FC
(for autonmous flight where the CC acts as an autopilot).

●	GC (ground control) SW (runs on PC) that is used to create a flight plan.
The flight plan sends the series of Mavlink commands required to complete the flight plan. 
(But I think, unlike the C++/Python autopilot programs, does not take into account input from the sim world?).

●	Joystick + SW that sends flight commands to FC.

