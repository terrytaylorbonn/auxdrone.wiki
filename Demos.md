I created several demos for key stages of my drone project. 

1 **[All sim](All-simulation).** This demos the first thing I did in Dec 2023. I found a Youtube demo (https://www.youtube.com/playlist?list=PLy9nLDKxDN683GqAiJ4IVLquYBod_2oA6) that was the only start-to-finish step-by-step example I could find (the documents on the Ardupilot website are worthless for any beginner). 

However, the Youtube series was 4 years old, parts outdated, a bit chaotic, and not numbered (there are over 100 install/config steps for the first 11 (of 23) videos, and the author did not number them; what is wrong with using numbers in documentation?). Also, versions are critical, and this video series magically switched ROS versions in the middle of the process (the author did not do things himself step-by-step). The Git docs and the video also often did not match, and it was not clear which to use.

It took me a few weeks, but somehow got it running. My doc is still a big rough, but all steps and numbered and its reproducible. A major effort. 

2 **[Partial sim + real CC/cam (no Gaz)](Progress).** (Jan 24) I repeated the first half of the original demo, but this time used a real companion computer (CC) and camera. I used Haarcascades for object recognition (AI).

3 **[Partial sim + real CC/cam + Gaz](Progress-Gazebo-simulation).**  (Feb 2 2024) I repeated the simulation with the CC/camera but this time added Gazebo (world sim tool). 