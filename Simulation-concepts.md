*The [Gdrive](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm) document **_concepts.docx** (draft) explains the concepts for the AI drone project in more detail.*

This diagram shows all the components of the simulated drone.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/89b256e7-fa7a-4d29-849a-50ff67cf3219)

- Total simulation. Simulate everything in sim world (Gazebo) on a Linux PC. Run a sim mission (for example, a sim camera on a sim copter recognizes a sim person and tells the copter to land near the person (search and rescue)). 

- Partial simulation. Testing AI requires a real camera and and CC. 
  - 1 A real PI camera sends video to the real Nano.
  - 2 The real Nano (or PI4) performs object recognition.
  - 3 The sim drone (SITL running on Ubuntu PC) sends sim sensor data (UDP) to the mission software program (on the Nano). 
  - 4 The mission program running on the Nano sends flight control commands (TCP) to the sim drone. 
basically you test your AI autonomous program safely on sim drone.

- World simulation. Simulate the copter's physical reaction in a sim world (Gazebo, in blue boxes).

- FC simulation. Sim FC (SITL) running Ardupilot firmware. 

- CC simulation. Simulate the CC CC (companion computer).

The diagram above also shows

- GCS. Ground control software (runs on PC) that creates the flight plan that is uploaded to the FC (the copter follows this flight plan unless instructed (for example, by the CC) to do otherwise. Also could include RC.

- Communication tools. Such as ROS, MavROS (Mavlink protocol to ROS), Pymavlink (Python library for Mavlink), and MavProxy.

