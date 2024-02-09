The Gdrive document 1_sim-all_P2_ros_node_mission_.docx (draft) shows how to write program C++ that becomes a ROS node and sends mission commands to FC via MavROS.

In the diagram below:
- **Video 07: Create ROS node code.** Create the .cpp files that create the ROS node that will send ROS commands MAVROS (MAVROS sends Mavlink commands to FC). DO a simple takeoff.
- **Video 08: Create ROS node mission code.** .cpp code that runs a mission.

Startup sequence
  - 1 Roslaunch runway.launch (starts GAZ and the non-existent ROS master)
  - 2 SITL
  - 3 MavROS (Roslaunch APM)
  - 4 Rosrun .cpp

I will add the port numbers later.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/3b216017-b5b2-42ff-8643-582ae65ee122)