(take simulink concepts from this doc [HAS_HITL_CONCEPTS_ML_8c_ML_Matlab_v24_24.0222.docx](https://drive.google.com/drive/folders/1fVs4uJFO2ZeZR7TNASCsFk_jhQbN-1_7))

- 1 Total simulation. Simulate everything in sim world (Gazebo) on a Linux PC. Run a sim mission (for example, a sim camera on a sim copter recognizes a sim person and tells the copter to land near the person (search and rescue)). 

    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b42b6fa5-a6a1-4207-b724-4511e6b66f9c)

- 2 AI-autonomous. Testing AI requires a real camera and and CC. 
  - A real PI camera sends video to the real Nano.
  - The real Nano (or PI4) performs object recognition.
  - The sim drone (SITL running on Ubuntu PC) sends sim sensor data (UDP) to the mission software program (on the Nano). 
  - The mission program running on the Nano sends flight control commands (TCP) to the sim drone. 
basically you test your AI autonomous program safely on sim drone.

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/791163e8-4fef-4dd2-83b2-977825bfa653)


- 3 HITL testing (real FC, but simulate frame, sensors and world). 

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/fda7ad17-34c9-4b2c-a303-7df72cb2a604)


- 4 Simulate nothing (test fly the copter and verify the AI/autonomous modes).

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/57858e06-1942-4e4e-92fc-2fd30fc36aee)



The diagram above also shows

- GCS. Ground control software (runs on PC) that creates the flight plan that is uploaded to the FC (the copter follows this flight plan unless instructed (for example, by the CC) to do otherwise. Also could include RC.

- RC. Joystick.

