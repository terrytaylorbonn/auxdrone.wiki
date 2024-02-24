(take simulink concepts from this doc [HAS_HITL_CONCEPTS_ML_8c_ML_Matlab_v24_24.0222.docx](https://drive.google.com/drive/folders/1fVs4uJFO2ZeZR7TNASCsFk_jhQbN-1_7))

- 1 Total simulation. Simulate everything in sim world (Gazebo) on a Linux PC. Run a sim mission (for example, a sim camera on a sim copter recognizes a sim person and tells the copter to land near the person (search and rescue)). 

    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e38e7f55-e7a8-47f3-bd0f-7b7a22da1393)


- 2 Partial simulation. Testing AI requires a real camera and and CC. 
  - A real PI camera sends video to the real Nano.
  - The real Nano (or PI4) performs object recognition.
  - The sim drone (SITL running on Ubuntu PC) sends sim sensor data (UDP) to the mission software program (on the Nano). 
  - The mission program running on the Nano sends flight control commands (TCP) to the sim drone. 
basically you test your AI autonomous program safely on sim drone.

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4f18c9bf-f680-49b1-ab95-d46f57f8cac4)


- 3 Simulate frame, sensors and world (simulate the copter's physical reaction in a sim world (Gazebo, in blue boxes)).

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f481d2d9-854c-48a1-a41c-a60b10ae0e52)


- 4 Simulate nothing (test fly the copter and verify the AI/autonomous modes).

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/57858e06-1942-4e4e-92fc-2fd30fc36aee)



The diagram above also shows

- GCS. Ground control software (runs on PC) that creates the flight plan that is uploaded to the FC (the copter follows this flight plan unless instructed (for example, by the CC) to do otherwise. Also could include RC.

- RC. Joystick.

