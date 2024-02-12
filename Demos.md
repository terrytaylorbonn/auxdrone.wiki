The following are a few demos/samples for of some of the things I got running. 

1 **[Total simulation](All-simulation) (Feb 2024).** I got my start with drones by doing a big [start-to-finish youtube series from Intelligent Quads](https://www.youtube.com/playlist?list=PLy9nLDKxDN683GqAiJ4IVLquYBod_2oA6) in Dec 2023 (was the only start-to-finish step-by-step demo I could find). I went through the whole series again Feb 9-12, 2024. THere are 4 docx files, for details see wiki pages [P1 core](https://github.com/terrytaylorbonn/auxdrone/wiki/1-Sim-all-P1-core), [P2 ROS node mission](https://github.com/terrytaylorbonn/auxdrone/wiki/1-Sim-all-P2-ROS-node-mission), [P3 AI autonomous](https://github.com/terrytaylorbonn/auxdrone/wiki/1-Sim-P3-AI-autonmous), and [P4 swarms](https://github.com/terrytaylorbonn/auxdrone/wiki/1-Sim-all-P4-other).

2 **[Partial sim + real CC/cam (no Gaz)](Partial-sim-no-Gaz) (Jan 2024).** I repeated the first half of the original demo, but this time used a real companion computer (CC) and camera. I used Haarcascades for object recognition (AI).

3 **[Partial sim + real CC/cam + Gaz](Partial-sim-with-Gaz) (Feb 2024).** I repeated the simulation with the CC/camera but this time added Gazebo (world sim tool). 

4 **[Gesture flight control](Partial-sim-with-gesture-control) (6 Feb 2024).** Uses mediapipe AI to recognize hand gestures (open, closed right hand) to control the simulated copter flight. In this example holding up an open right hand (in front of usb camera) causes the sim copter to pause the mission (the CC could then take over control). A close right hand (fist) continues the mission. 

