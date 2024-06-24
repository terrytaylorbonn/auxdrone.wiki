24.0624

In this part 1 ([Gdrive](https://drive.google.com/drive/folders/1O9oCog6AdZLO7T58Yyv8QL_9fuow7yXT)) all components are simulated (including the world). This kind of simulation is valuable because
- The flight computer (FC) controls all surfaces (just the rotors). Simple Mavlink commands are sent to FC to fly the copter. Therefore copter reaction to flight commands can be simulated accurately.
- Ground control stations (QGC, MP) are computer based anyway.
- The CC (mission, companion computer) runs several protocols (ROS, MAVROS, MAVLINK, MAVPROXY) that can be simulated accurately.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/205e3bd7-c1d7-436b-a29f-e5703b35203e)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f60bcd2d-174e-41a3-89cf-6bfe7cdb4a82) ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ca738f32-6e69-485b-bcaf-e7074b08d8b1)

For Ardupilot


- [10.1 SITL AP Core (SITL, Gaz, ROS)](https://github.com/terrytaylorbonn/auxdrone/wiki/10.1-SITL-core)
- [10.2 SITL AP C++ mission as ROS node](https://github.com/terrytaylorbonn/auxdrone/wiki/10.2-SITL-cpp-mission-as-ROS-node)
- [10.3 SITL AP AI Yolo obj recog](https://github.com/terrytaylorbonn/auxdrone/wiki/10.3-SITL-AI-yolo-obj-recog)
- [10.4 SITL AP Lidar obj avoid](https://github.com/terrytaylorbonn/auxdrone/wiki/10.4-SITL-Lidar-obj-avoid)
- [10.5 SITL AP Drone swarm](https://github.com/terrytaylorbonn/auxdrone/wiki/10.5-SITL-Swarm)
- [10.6 SITL AP Flight planners](https://github.com/terrytaylorbonn/auxdrone/wiki/10.6-SITL-Flight-planners)



For PX4

- [10.7 SITL PX4 Core (SITL, Gaz, ROS)](https://github.com/terrytaylorbonn/auxdrone/wiki/10.7-SITL-PX4-core) 24.0219
- [10.8 SITL PX4 Matlab UAV toolbox](https://github.com/terrytaylorbonn/auxdrone/wiki/10.8-SITL-Matlab-UAV-toolbox) 24.0222
- [10.8 SITL PX4 Matlab AI sim](https://github.com/terrytaylorbonn/auxdrone/wiki/10.9-SITL-Matlab-AI) 24.0225


PS1: I include Matlab for one reason because I read that parts of the PX4 code were auto-generated from Matlab.


PS2: The Ardupilot part follows a [video series put together by Eric from Intelligent Quads 4 years ago](https://www.youtube.com/playlist?list=PLy9nLDKxDN683GqAiJ4IVLquYBod_2oA6). My docx's make things easier to follow (and I verified each step many times), but I could not have made such fast progress without his series. His is the only (genuinely) step-by-step intro to the drone world that I have found.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/0b74d59e-0916-4d7f-82c7-e5a98e572014)
