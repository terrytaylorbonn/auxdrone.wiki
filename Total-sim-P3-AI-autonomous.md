The Gdrive document 1_sim-all_P3_ai_auton_.docx (draft) shows how to create ROS programs for the object recog Camera and avoidance Lidar.

For the camera in the diagram below:
- Video 11: Install Darknet_ROS. Nvidia toolkit (I did not). Clone darknet. Build/source. Update ros.yaml (messages). Run sim (roslaunch hills.launch, startsitl.sh, view topics). roslaunch darknet_ros.launch. roslaunch iq_sim apm.launch. takeoff and put person in view (recognized).


    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7a3bb3ec-b08e-401a-855d-6990bb753042)

- Video 12: Write sub.cpp. catkin build. rosrun sub (no manual takeoff; sub.cpp is ROS subscriber). Add table. 


    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/33cbec18-d5fc-407a-a17f-6651fe505008)


- Video 13: Write sr.cpp (search and rescue). Catkin build. roslaunch apm.launch (mavros). roslaunch darknet_ros.launch. move person (copter already in air). Darket node gets camera shots, sub.cpp gets darknet boxes and if person recognized gives land command. 

    
    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/1c18865e-6667-4c52-b229-182950b50059)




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