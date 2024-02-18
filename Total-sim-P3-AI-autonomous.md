The Gdrive document 1_sim-all_P3_ai_auton_.docx (draft) shows how to create ROS programs for the object recog Camera and avoidance Lidar.

For the camera in the diagram below:
- Video 11: Install Darknet_ROS. Nvidia toolkit (I did not). Clone darknet. Build/source. Update ros.yaml (messages). Run sim (roslaunch hills.launch, startsitl.sh, view topics). roslaunch darknet_ros.launch. roslaunch iq_sim apm.launch. takeoff and put person in view (recognized).


    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/c8ca5c47-5ea0-4e8e-bb88-92f09d95e138)


- Video 12: Write sub.cpp
- Video 13: Run. Darket node get camera shots, sub.cpp gets Darknet boxes (recognized objects).

Startup sequence 1
.....

Startup sequence 2 ??

I will add the port numbers later.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/23400a66-4103-4e3d-961d-91ec81d22a47)


For the lidar in the diagram below:
- Video 14: Add lidar to Gazebo
- Video 15: Write avoidance.cpp
- Video 16: Run. Avoidance gets lidar ROS messages, send ROS messages to FC (to avoid hitting something)

Startup sequence 1
- 1 roslanch iq_sim lidar.launch (starts ROS)
- 2 start SITL
- 3 roslaunch APM
- rosun avoidance.cpp

I will add the port numbers later.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/eb6d6853-e78f-437f-9828-5b39093bba5f)