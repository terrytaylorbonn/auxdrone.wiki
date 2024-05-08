(24.0508 was "Total sim P3a AI Yolo")

The Gdrive document 1_sim-all_P3_ai_auton_.docx (first part "a" ) shows how to implement Yolo3 object recognition.

For the camera in the diagram below:
- Video 11: Install Darknet_ROS. Nvidia toolkit (I did not). Clone darknet. Build/source. Update ros.yaml (messages). Run sim (roslaunch hills.launch, startsitl.sh, view topics). roslaunch darknet_ros.launch. roslaunch iq_sim apm.launch. takeoff and put person in view (recognized).


    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7a3bb3ec-b08e-401a-855d-6990bb753042)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/2840b794-318d-45d4-b194-391f598da227)


- Video 12: Write sub.cpp. catkin build. rosrun sub (no manual takeoff; sub.cpp is ROS subscriber). Add table. sub.cpp receives the ROS messages and prints out (red square).


    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e62f3970-5d48-4ab7-a307-e3889b14d295)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/0ad3b0b6-c0e8-4e88-bf9b-f0ab457b262c)




- Video 13: Write sr.cpp (search and rescue). Catkin build. roslaunch apm.launch (mavros). roslaunch darknet_ros.launch. move person (copter already in air). Darket node gets camera shots, sub.cpp gets darknet boxes and if person recognized gives land command. 

    
    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/1170eb79-0a4c-4742-9cba-4f72d01d5b90)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/3eb45524-3fdb-4a2e-83fe-3a46b7bcb1f1)

