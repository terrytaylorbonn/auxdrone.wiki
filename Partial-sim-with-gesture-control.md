(6 Feb 2024). Uses mediapipe AI to recognize hand gestures (open, closed right hand) to control the simulated copter flight. In this example holding up an open right hand (in front of usb camera) causes the sim copter to pause the mission (the CC could then take over control). A close right hand (fist) continues the mission.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b69e1203-08f3-4c11-9a72-4f3b9afc7e7c)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/10c35391-f724-402f-b36d-6bba0a427578)


In script I modified for this example the above screenshot does not show the tracing (actually it does, but not long enough for you to see it). Below are examples from the unmodified script that show the tracing.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/781af8e5-9c25-434b-bbde-6bac8d5b4dc1)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4ffd849b-6a70-4ccc-b261-e0c949266f23)


For (draft) details see the first chapter in 
- [Gdrive](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ)
- Document **B1-3a-1_pymavlink_mediapipe_vxx_24.xxxx.docx** first chapter section "24.0206-1 guesture control (works)"

FYI: There are many mediapipe variations to use. These are also interesting. 

Drawing with the finger (left) or (right) using full body gestures (this would best for controlling a copter outside, but these mediapipe examples (that I found) do not contain the recognition part, only the tracing)... maybe do this in the near future).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/8056b0ff-fdbc-4332-b977-9851c07b3e22)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/391d5269-2f03-40f8-8d03-3330d974e46b)

Note that gestures are not exactly a part of my eventual goal. But I thought it would be interesting to be able to control a copter with gestures. Note that mediapipe has a full suite of AI tools.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e9af616f-3119-4bc1-992a-cb811d380a18)