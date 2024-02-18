The Gdrive document 1_sim-all_P3_ai_auton_.docx (second part "b" ) shows how to implement object avoidance with Lidar.

For the lidar in the diagram below:
- Video 14: Add lidar to Gazebo. Add to runway.world. roslaunch runway.launch. Insert target box in Gazebo. rostopic echo /spur/laser/scan.
- Video 15/16: Write avoidance.cpp. Catkin build. roslaunch lidar.launch. startsitl.sh. roslaunch apm.launch. rosrun iq_gnc avoidance. Move box toward copter, copter moves away (CC sends ROS messages to MavROs which sends Mavlink).

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/c21a5e7c-aeec-4e4c-9644-09e988e6742a)


Startup sequence: (1) roslanch iq_sim lidar.launch (starts ROS), (2) SITL, (3) roslaunch APM, (4) rosun avoidance.cpp

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/eb6d6853-e78f-437f-9828-5b39093bba5f)