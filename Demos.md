The following are demos for of some of the things I got running (the latest is #4). 

1 **[All sim](All-simulation) (Dec 2023).** I did the examples from a Youtube demo series (https://www.youtube.com/playlist?list=PLy9nLDKxDN683GqAiJ4IVLquYBod_2oA6) that was the only start-to-finish step-by-step demo I could find. 

2 **[Partial sim + real CC/cam (no Gaz)](Partial-sim-no-Gaz) (Jan 2024).** I repeated the first half of the original demo, but this time used a real companion computer (CC) and camera. I used Haarcascades for object recognition (AI).

3 **[Partial sim + real CC/cam + Gaz](Partial-sim-with-Gaz) (Feb 2024).** I repeated the simulation with the CC/camera but this time added Gazebo (world sim tool). 

4 **[Gesture flight control](Partial-sim-with-gesture-control) (6 Feb 2024).** Uses mediapipe AI to recognize hand gestures (open, closed right hand) to control the simulated copter flight. In this example holding up an open right hand (in front of usb camera) causes the sim copter to pause the mission (the CC could then take over control). A close right hand (fist) continues the mission. 

5 **[1 Sim all P1 core](1-Sim-all-P1-core)**. Did fresh install on new unbuntu (tt16 = 16th ubuntu version; required because only 1 ROS version on OS, and difficult to uninstall cleanly), ran thru P1 core, working, had some errors. Every installation a new experience. Doc 1_sim-all_P1_core_tt16_v44_.docx.
