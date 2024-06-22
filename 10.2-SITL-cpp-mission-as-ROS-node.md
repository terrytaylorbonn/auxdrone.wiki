(24.0508 was "Total sim P2 ROS")


The Gdrive document 1_sim-all_P2_ros_node_mission_.docx (draft) shows how to write program C++ that becomes a ROS node and sends mission commands to FC via MavROS.

In the diagram below:
- **Video 07: Create ROS node code.**  @100 catkin dirs in sublime. @140 clone iq_gnc (his api). @210 Add to CMakeLists.txt. square.cpp. (just use gnc_tutorial.cpp, completed version). Creates the ROS node that sends ROS commands to MAVROS (MAVROS sends Mavlink commands to FC). @850 catkin build. source bashrc. @930 startup sequence 1 Roslaunch iq_sim runway.launch (starts GAZ and the non-existent ROS master) 2 startsitl.sh 3 roslaunch iq_sim apm.launch (MavROS) 4 rosrun iq_gnc square.cpp @1135 takeoff. 

- **Video 08: Create ROS node mission code.** .cpp code that runs a mission.


I will add the port numbers later.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/0b0cb83b-61c1-48d4-a39a-af96401902ed) 
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4dc83066-c7eb-4509-a5d3-2dd191f09799)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a5d87e6a-5884-4f36-81d2-c8c1f70dd08a)

