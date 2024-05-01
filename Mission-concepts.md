Mission concepts are quite complex, and I don't have much experience. But the best way to understand is a simple example. 

Feb 2024 one my favorite Taiwanese bloggers (Mark from "Mark Space") posted a (as usual technically excellent) video that kind of sums up the kind of stuff I wanted to learn to do with an AI drone. 

https://www.youtube.com/watch?v=L0LLey8mILc 

During the first 5 mins he focuses on drones in Ukraine. The following screenshot shows how mines give off heat at night more than earth (the FLIR image bright spots are mines). **The key requirements for this mission** are 
  - CC and camera (FLIR) that have the best price/performance (power usage needs to be within the limits of the drone/battery)
  - AI algorithm that provides best detection for this specific scenario with the limitations of the CC/camera (my need to try several at the field) 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a9d87f34-cecf-4889-a101-e14d2df32d15)

In the screenshot below note the red square. This is the mission map from the mission planner the soldier is using. This shows the flight path the drone will take.  

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/8d96ad39-6838-42bd-a79e-11adbde492d9)

An AI drone would
  - Detect warm objects (object detection) 
  - Recognize which objects are mines (object recognition)
  - Take any required action (autonomously) 
   

