17/18 for MissionPlanner adn RC controller will conver in Part 4.

20-22 drone swarms maybe cover later.


![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ad7a173c-c0d8-4158-8575-ea67fd716cc6)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7e396a96-a69b-4b5b-8f36-782b81870969)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/30d131fb-01fe-4941-b6d5-e4ecf5c8792e)





The Gdrive document [A1_sim-all_P1_core_v47_24.0213.docx (v47 24.0213)](https://drive.google.com/drive/folders/1O9oCog6AdZLO7T58Yyv8QL_9fuow7yXT) shows how to set up the basic core Gazebo world/drone simulation in Linux. Below left shows the flying sim copter with sim camera, and below right is the camera view (the brown box is a book shelf).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f56768d7-e21c-4483-9977-5950cc246cb2)

The following diagram shows the components (I will add port numbers later).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/45af97a3-4280-4a67-b759-d177d267e4e6)  

The numbers in the diagram above refer to the youtube video numbers:
- **Video 02: SITL, Mavproxy.** @300 Clone SITL, dependencies, @530 install future, pymavlink, Mavproxy (GCS). bashrc. @700 build arducopter. @800 run sitl.