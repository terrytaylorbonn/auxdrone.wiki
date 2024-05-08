In this part 1 ([Gdrive](https://drive.google.com/drive/folders/1O9oCog6AdZLO7T58Yyv8QL_9fuow7yXT)) all components are simulated (including the world). This kind of simulation is valuable because
- The flight computer (FC) controls all surfaces (just the rotors). Simple Mavlink commands are sent to FC to fly the copter. Therefore copter reaction to flight commands can be simulated accurately.
- Ground control stations (QGC, MP) are computer based anyway.
- The CC (mission, companion computer) runs several protocols (ROS, MAVROS, MAVLINK, MAVPROXY) that can be simulated accurately.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/205e3bd7-c1d7-436b-a29f-e5703b35203e)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f60bcd2d-174e-41a3-89cf-6bfe7cdb4a82) ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ca738f32-6e69-485b-bcaf-e7074b08d8b1)

For Ardupilot

  - [xxxAP1 Core (SITL, Gazebo, ROS)](Total-sim-P1-core)
  - [xxAP2 C++ mission as ROS node](Total-sim-P2-ROS)
  - [xxxAP3a AI Yolo object recognition](Total-sim-P3a-AI-Yolo)
  - [xxxAP3b Lidar object avoidance](Total-sim-P3b-Lidar)
  - [xxxAP4 Drone swarm](Total-sim-P4-swarms)
  - [xxxAP5 Flight planners](Total-sim-P5-flight-planners)

  - [SIMAP1 Core (SITL, Gazebo, ROS)](https://github.com/terrytaylorbonn/auxdrone/wiki/SIMAP1-Core)
  - [SIMAP2 C++ mission as ROS node](https://github.com/terrytaylorbonn/auxdrone/wiki/SIMAP2-CPP-mission-as-ROS-node)
  - [SIMAP3a AI Yolo object recognition](https://github.com/terrytaylorbonn/auxdrone/wiki/SIMAP3a-Yolo-obj-recog)
  - [SIMAP3b Lidar object avoidance](https://github.com/terrytaylorbonn/auxdrone/wiki/SIMAP3b-Lidar-obj-avoid)
  - [SIMAP4 Drone swarm](https://github.com/terrytaylorbonn/auxdrone/wiki/SIMAP4-Drone-swarm)
  - [SIMAP5 Flight planners](https://github.com/terrytaylorbonn/auxdrone/wiki/SIMAP5-Flight-planners)


For PX4

  - [xxxxxX1 Core (SITL, Gazebo, ROS)](Total-sim-PX4-core) 24.0219
  - [xxxxxX2 Matlab UAV toolbox](Total-sim-PX4-Matlab-UAV) 24.0222
  - [xxxxxxX3 Matlab AI sim](Total-sim-PX4-Matlab-AI) (todo)

  - [SIMX1 Core (SITL, Gazebo, ROS)](https://github.com/terrytaylorbonn/auxdrone/wiki/SIMX1-Core) 24.0219
  - [SIMX2 Matlab UAV toolbox](https://github.com/terrytaylorbonn/auxdrone/wiki/SIMX2-Matlab-UAV-toolbox) 24.0222
  - [SIMX3 Matlab AI sim](https://github.com/terrytaylorbonn/auxdrone/wiki/SIMX3-Matlab-AI-sim) 24.0225




The Ardupilot part follows a [video series put together by Eric from Intelligent Quads 4 years ago](https://www.youtube.com/playlist?list=PLy9nLDKxDN683GqAiJ4IVLquYBod_2oA6). My docx's make things easier to follow (and I verified each step many times), but I could not have made such fast progress without his series. His is the only (genuinely) step-by-step intro to the drone world that I have found.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/0b74d59e-0916-4d7f-82c7-e5a98e572014)

<br/><br/><br/><br/>

### NOTES =======================================


#### Using SITL with X-Plane 10/11

https://ardupilot.org/dev/docs/sitl-with-xplane.html


![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/6d3e9b42-023b-49df-a35e-f9b3d49286bc)



#### 2017 Quadcopter Simulation and Control Made Easy - MATLAB and Simulink Video (TT: solidworks)

https://www.youtube.com/watch?v=fpJZSQmqDVk

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/be8190cf-0744-44c4-bc35-88d7e6f56d69)

