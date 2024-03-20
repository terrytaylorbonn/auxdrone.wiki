(as of 24.0312, X500 is out of stock from my US supplier... waiting...)

The idea for this section is a list of copter configs for different missions.
Mix and match components, frames, FCs, software, CCs, CC flight software, etc.

=================================================


from hitl..................................



The diagram below summarizes the components and connections for HITL. 
- Core components are 
  - FC (Pixhawk with PX4 firmware)
  - Nano (CC, the AI computer with its AI camera)
- Almost all real components are used (the goal is to test real components and connections without flight as much as possible):
  - Those not in the simulation box can be tested real for flight simulation.
  - The real frame (with PD, ESCs, motors, and battery) and real sensors (GSP, inertial) could be non-flight tested (power up, etc; tie the frame down to avoid takeoff).
  - The real battery and PD (power distribution) could be tested for real during flight simulation (TERRY: PUT THESE IN OWN BOX).
- The connections 
  - In part 1 everthing was simulated (connections were TDP, UDP, USB, etc). 
  - In part 2 the focus was on AI algorithms (camera was connected via USB).
  - In this part 3 the real flyready platform connections need to be made (not always simple).



-----------------------------------------------------



The #4 goal is power-on testing of a completely wired and ready to fly system (the next step is flight testing). At this point (24.0320), much of this is a guess. But I think 
- Assemble the complete drone. 
- Complete HW2 and HW3 wiring. 
- Power on with battery.
- No flight sim (for one thing, inertial and GPS would give false data). 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/735b4b56-c352-47b0-b171-b9e31c180124)

xxxx

========================================


Build the real drone.
Configure the drone with Mission Planner (right below; there are a lot of configuration/calibration steps). 
Then test flight with joystick or RC.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f9dd5ed3-717a-49d8-8b70-570ca621b766)![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/d9a6c1b5-4433-45f5-a014-41e2c62e4efb)

The drone will have either PI4 (left) or Nano dev kit board (right) mounted somewhere.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/8a5d6667-b910-4363-8387-fe128dbba6a3)
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/44d84564-bd0f-4ab3-80eb-fcd8d8b218e7)
