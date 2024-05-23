24.0523 out of date.
But I will leave it like this for a while. 
Shows how I originally planned to do things (based on what I read).
See [Wiki organization](https://github.com/terrytaylorbonn/auxdrone/wiki/Wiki-organization) for a more accurate uptodate explanation.

-------------------------------------------------

This project defines 6 development stages:

- **[Part 1 Total simulation ](Part-1-Total-simulation)**. Simulate everything in sim world (Gazebo) on a Linux PC. Run a sim mission (for example, a sim camera on a sim copter recognizes a sim person and tells the copter to land near the person (search and rescue)). 

    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4cbdf80f-0569-4975-8891-d1394b8db867)

    The diagram above also shows

    - GCS. Ground control software (runs on PC) that creates the flight plan that is uploaded to the FC (the copter follows this flight plan unless instructed (for example, by the CC) to do otherwise. Also could include RC.

    - RC. Joystick.


- **[Part 2 Real AI HW](Part-2-Real-AI-HW)**. Running AI algorithms on the real HW (HW specifies is quite important for AI). 
  - A real PI camera sends video to the real Nano.
  - The real Nano (or PI4) performs object recognition.
  - The sim drone (SITL running on Ubuntu PC) sends sim sensor data (UDP) to the mission software program (on the Nano). 
  - The mission program running on the Nano sends flight control commands (TCP) to the sim drone. 
basically you test your AI autonomous program safely on sim drone.

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/02695182-28eb-456e-833c-84b6af9b7233)


- **[Part 3 Real FC (HITL)](Part-3-Real-FC-HITL)**. Adding a real FC (with simulated frame, sensors and world). 

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/fda7ad17-34c9-4b2c-a303-7df72cb2a604)


- **[Part 4 Basic platform build](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-4-Basic-platform-build)**. Test flights and verification of AI/autonomous modes.

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b61b7399-b9e2-4195-bdd7-e9e9e61a6a03)




- **[Part 5 Mission platform build](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-5-Mission-platform-build)**. STM32 tools, FC firmware dev and APIs, ROS, and wired comms.

- **[Part 6 Mission platforms](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-6-Mission-platforms)**. Building specific mission platforms, such as for mine clearance of target lockon.



<br>

*TODO: take simulink concepts from this doc [HAS_HITL_CONCEPTS_ML_8c_ML_Matlab_v24_24.0222.docx](https://drive.google.com/drive/folders/1fVs4uJFO2ZeZR7TNASCsFk_jhQbN-1_7)*



