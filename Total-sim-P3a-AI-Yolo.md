The Gdrive document 1_sim-all_P3_ai_auton_.docx (first part "a" ) shows how to implement Yolo3 object recognition.

For the camera in the diagram below:
- Video 11: Install Darknet_ROS. Nvidia toolkit (I did not). Clone darknet. Build/source. Update ros.yaml (messages). Run sim (roslaunch hills.launch, startsitl.sh, view topics). roslaunch darknet_ros.launch. roslaunch iq_sim apm.launch. takeoff and put person in view (recognized).


    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7a3bb3ec-b08e-401a-855d-6990bb753042)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/2840b794-318d-45d4-b194-391f598da227)


- Video 12: Write sub.cpp. catkin build. rosrun sub (no manual takeoff; sub.cpp is ROS subscriber). Add table. 


    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e62f3970-5d48-4ab7-a307-e3889b14d295)  
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/feaf6420-265c-4182-ad73-2fafac23483f)




- Video 13: Write sr.cpp (search and rescue). Catkin build. roslaunch apm.launch (mavros). roslaunch darknet_ros.launch. move person (copter already in air). Darket node gets camera shots, sub.cpp gets darknet boxes and if person recognized gives land command. 

    
    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/1c18865e-6667-4c52-b229-182950b50059)


I will add the port numbers later.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/23400a66-4103-4e3d-961d-91ec81d22a47)

