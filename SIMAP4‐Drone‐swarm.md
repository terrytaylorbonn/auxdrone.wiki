(24.0508 was "Total sim P4 swarms")

The [Gdrive](https://drive.google.com/drive/folders/1O9oCog6AdZLO7T58Yyv8QL_9fuow7yXT) document **A1_sim-all_P4_swarm.docx** shows how to configure drone swarms in the total simulation environment. 

MavProxy console, SITL, and Gazebo

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/fadb621a-0ede-4657-974d-74c304a81f8b)


- **Video 20: Basic drone swarm sim.** Config model.config, model.sdf for each drone. @520 replace the runway.world drone models (why?). Roslaunch runway.launch. Takeoff both copters. 

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/15835803-35f2-42eb-85b5-14269be6e8e1)


- **Video 21: Swarm with AP and QGC.** Add vehicleinfo.py entries. Set gazebo-drone1/2.parm file SYSID_THISMAV=1/2. Add QGC comm links 1/2. Roslaunch runway.launch. sim_vehicle.py -f gazebo-drone1/2 --console-I0/1. QGC connect and takeoff for 1/2.

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/6273a7ed-ebd1-4d0c-8c29-d5fbe692d4d7)
 

- **Video 22: Swarm with AP and MavROS.** Write square.cpp, multi-square.launch. (1) Roslaunch multi_drone.launch (Gazebo + ROS). (2) sim_vehicle.py -f gazebo-drone1/2 --console -I0/1 (SITL+MavProxy 1/2).  (3) Roslaunch multi-apm.launch (MavROS). (4) Roslaunch iq_gnc multi_square.launch (SITL's go into mode guided and takeoff). 

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/0d12bb4a-09a7-4d5e-bc85-46e293123c37)




