The Gdrive document 1_sim-all_P3_ai_auton_.docx (second part "b" ) shows how to implement object avoidance with Lidar.

For the lidar in the diagram below:
- Video 14: Add lidar to Gazebo. Add to runway.world. roslaunch runway.launch. Insert target box in Gazebo. rostopic echo /spur/laser/scan.
- Video 15: Write avoidance.cpp. Catkin build. roslaunch lidar.launch. startsitl.sh. roslaunch apm.launch. rosrun iq_gnc avoidance. Move box toward copter, copter moves away.

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5223d1de-a284-4e6c-a331-0a7334de5968)


- Video 16: Run. Avoidance gets lidar ROS messages, send ROS messages to FC (to avoid hitting something)

Startup sequence 1
- 1 roslanch iq_sim lidar.launch (starts ROS)
- 2 start SITL
- 3 roslaunch APM
- rosun avoidance.cpp

I will add the port numbers later.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/eb6d6853-e78f-437f-9828-5b39093bba5f)