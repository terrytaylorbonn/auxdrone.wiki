24.0907

Been making progress with demos ([docx's](https://drive.google.com/drive/folders/1mIe-s-P9aOe31bGsq_tpfvvilDis7_Zy)) EVEN WITH KYIV BLACKOUTS!!!, figuring out the kalman math. 

Content:
- 0 Kalman concepts (my viewpoint) 
- 1 My main kalman working docs 
- 2 OTHER KALMAN WORKING DOCS
- 3 Matlab kalman (From Epic 4 24.0831)
- other
  - 4 Python
  - 5 Navigation (vectornav)

https://www.kalmanfilter.net/default.aspx

https://grpc.io/docs/languages/python/basics/

<br>
<br>

## 0 Kalman concepts *(I will redo this section soon...)*

![image](https://github.com/user-attachments/assets/b86f5407-34fc-483b-9572-81fb2c39713c)

Kalman is (I think; I've not talked with any Kalman guru about this) the core python algos that I need to understand to create the final missing autonomous AI drone puzzle piece: The algo that will compute a smooth flight trajectory to a moving target (like a good pilot now does). I think both the Ukrainians/Russians are working on this for kamikadze drones now.

I was (for a short time) working on a drone project (for an American NGO) for a fiber optic drone for the Ukrainian front. The fiber optics would prevent the drone from being jammed. From what I have heard, there are several reasons why this approach is not worth it. I would think the real solution would be to simply have 
- The copter moves fast (and low) all the time to avoid being in the sites of some "drone-downing gun" for a significant period of time. 
- When jammed (comms to pilot are cut off), the drone go 100% autonomous. **For this it needs a Kalman filter to make a smooth flight pursuit.** Something like diagram below (in this situation, the target (gates) dont move, the copter just computes the flight path; only pic I have on hand, would imagine many concepts are same with Kalman).

   ![image](https://github.com/user-attachments/assets/1fa94dc9-f411-42f0-bbe4-1acfb3a96dce)

Note above: Thats really sophisticated. And the UKR/RU military is for sure doing some sophisticated stuff. I am, of course, not trying to "compete" with them, not trying to build something to give the Ukrainians (like that American NGO), but rather to learn the basics, taking inspiration from what they are probably doing.

<br>
<br>

## 1 My main kalman working docs in [(click here to view in gdrive)](https://drive.google.com/drive/folders/1mIe-s-P9aOe31bGsq_tpfvvilDis7_Zy)

These 2 docs for the dot tracking algo:
- #1a visual computer (VC)
- #1b NickNair

![image](https://github.com/user-attachments/assets/c35b2e30-f1ff-4b2f-b459-8cc46a461501)

Hands on great videos
- #2a cppmonk (vscode)
- #2b rlabbe (notebook)

![image](https://github.com/user-attachments/assets/57f9edec-91ab-4282-8a67-1179e8370d6c)

not done yet, these are more uni type...
- #3a hk
- #3b toronto
- #3c (pdf reference)

![image](https://github.com/user-attachments/assets/1320a63d-4b30-4420-a599-6b74ad561c44)





<br>


#### #1a 21_33_kalman_motion_prediction_VC_.docx

Great simple demo 
- tracks a red dot moving in front of 920 camera
- kalman creates a blue circle that is the predication of next location
- No GIT (i typed in what i think is all his code)
- Runs no errors on windows (does nothing; using v4l2)
- will try on JNano soon

![image](https://github.com/user-attachments/assets/c58ecf7c-eb80-4ca1-8350-c4b9d1bb0dc8)

##### Using Kalman Filter to Predict Motion
[VisualComputer](https://www.youtube.com/@visualcomputer5434)
https://www.youtube.com/watch?v=VJ-gB9izieU


![image](https://github.com/user-attachments/assets/0f175d8c-feaf-40af-8d93-361b8337cbd9)


<br>

#### #1b 20.1_33b_(36)_kalman_opencv_demos_v02_24.0830 

 nicknair

https://colab.research.google.com/drive/1j5PNpZqCpuVx7-zxJMMQfHY8Ucl-jqD2#scrollTo=zIFHayI5EdSm

https://github.com/NickNair/Multiple-Object-Tracking-using-Kalman-Filter?tab=readme-ov-file

![image](https://github.com/user-attachments/assets/e0254900-7108-46e4-a640-f74ca77f9a86)


<br>



#### #2a 20.1_35_kalman_cpp_monk_.docx

My version of The best intro youtube to python kalman (has git). step by step , works. 

![image](https://github.com/user-attachments/assets/963724b8-8b24-494d-9e87-90bffbc82d3e)

Tracking example (@4200)

![image](https://github.com/user-attachments/assets/12ac111f-ef75-474f-b055-02454428f410)

At the end of docx I compare his equations to wiki versions and explain in simple english what it all means.

![image](https://github.com/user-attachments/assets/511ad1dd-5a05-44e3-9225-408377e189d2)




##### cppmonk

Understand & Code a Kalman Filter in Python and C++ [Intro]
[CppMonk](https://www.youtube.com/@cppmonk3731)
[Part 2, Python]
https://www.youtube.com/watch?v=m5Bw1m8jJuY&list=PLvKAPIGzFEr8n7WRx8RptZmC1rXeTzYtA&index=3

![image](https://github.com/user-attachments/assets/8a3a80f9-c56b-47ac-b36a-7c5ac5967d75)


[Play all](https://www.youtube.com/watch?v=X42HqGthOqs&list=PLvKAPIGzFEr8n7WRx8RptZmC1rXeTzYtA&pp=iAQB)
Understanding & Code a Kalman Filter: Python and C++
[CppMonk](https://www.youtube.com/@cppmonk3731)
8 videos 59,910 views Last updated on Aug 23, 2020
https://www.youtube.com/playlist?list=PLvKAPIGzFEr8n7WRx8RptZmC1rXeTzYtA

![image](https://github.com/user-attachments/assets/0182e2a6-58a3-40af-8933-aca3198e2a20)

##### cbecker/kalman_python_cpp (suspicously similar to cppmonk :) )

https://github.com/cbecker/kalman_python_cpp
![image](https://github.com/user-attachments/assets/0216978f-d8bd-4f7c-b0b4-69b6b91bd2a3)




<br>


#### #2b 20.1_32_kalman_rlabbe_.docx

Massive jupyter notebook. All examples work on my pc. For in depth study.

![image](https://github.com/user-attachments/assets/092b9abe-6b82-4414-95bf-d4f86a90c06c)

<br>


#### #3a 20.1_34_kalman_hkust_.docx

Great conceptual overview. Finance. 

![image](https://github.com/user-attachments/assets/941c068d-d1fc-43c2-920c-630f4be6869a)


<br>


#### #3b 20.1_31_kalman_toronto_.docx 

Coursera course. Can take for free?? not tried it yet. self-driving cars.

![image](https://github.com/user-attachments/assets/995a6073-a6aa-4e74-9d18-f4617e03ca73)


<br>
<br>

<!-- 
## 2 Other docs (in private dir for now (have passwords, tokens maybe)

My working files. Some have confidential info.. will maybe published "sanitized" versions later.

I also have to get some real python skills, so exploring various topics hands-on. I take a course in Python from 24.10-12 in USA. Hope to make good progress, get advice from the prof, get certified.

![image](https://github.com/user-attachments/assets/4034c8c9-1f1d-4079-b547-0c8d517aeb20)

-->


## 2 OTHER KALMAN WORKING DOCS


<br>


### Visually Explained: Kalman Filters
[Visually Explained](https://www.youtube.com/@VisuallyExplained)
https://www.youtube.com/watch?v=IFeCIbljreY

![image](https://github.com/user-attachments/assets/f5822833-bfb9-40e1-b69a-b1038681b6c3)
<br>

### Kalman Filter for Beginners
[Augmented AI](https://www.youtube.com/@Augmented_AI)
https://www.youtube.com/watch?v=bm3cwEP2nUo

![image](https://github.com/user-attachments/assets/ef444d88-244b-4cce-97cf-a7bbf6f9b227)
<br>

### shane ross: Kalman Filter for Beginners, Part 1 - Recursive Filters & MATLAB Examples
[Dr. Shane Ross](https://www.youtube.com/@ProfessorRoss)
https://www.youtube.com/watch?v=HCd-leV8OkU

![image](https://github.com/user-attachments/assets/fab46118-00f9-41bd-9d2c-7ff6d970b6a0)

<br>

### State Estimation and Localization for Self-Driving Cars
This course is part of [Self-Driving Cars Specialization](https://www.coursera.org/specializations/self-driving-cars)

https://www.coursera.org/learn/state-estimation-localization-self-driving-cars
![image](https://github.com/user-attachments/assets/12de79df-748d-41a7-abb3-f1ed842e2854)
<br>

### Designing Kalman Filters
https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python/blob/master/08-Designing-Kalman-Filters.ipynb

![image](https://github.com/user-attachments/assets/8b397782-93e7-4c10-a757-314b1bf6e3b5)

<br>
<br>



## 2 Matlab kalman (From Epic 4 24.0831) 


![image](https://github.com/user-attachments/assets/40bc2c28-c8e2-43ad-965b-78ccc45ee821)

https://www.mathworks.com/help/vision/ug/using-kalman-filter-for-object-tracking.html

![image](https://github.com/user-attachments/assets/dfcc06ba-f8a2-4055-83a7-b671a0232fbf)

https://www.mathworks.com/help/vision/tracking-and-motion-estimation.html?s_tid=CRUX_lftnav

![image](https://github.com/user-attachments/assets/176004df-42f6-47e5-9109-a528afb2136d)


<br>
<br>

## 4 Python 

- https://www.geeksforgeeks.org/python-design-patterns/?ref=outind
- https://www.geeksforgeeks.org/software-design-patterns/
- https://www.geeksforgeeks.org/pandas-tutorial/?ref=outind
- https://www.geeksforgeeks.org/introduction-to-pandas-in-python/
- https://www.geeksforgeeks.org/python-pandas-dataframe/
- https://www.geeksforgeeks.org/introduction-to-pandas-in-python/
- https://www.geeksforgeeks.org/creational-design-pattern/
- https://www.geeksforgeeks.org/courses/master-python-complete-beginner-to-advanced?utm_campaign=256_python&utm_medium=shm&utm_source=gfgcontent&ref=shm
- https://www.geeksforgeeks.org/python-programming-language-tutorial/
- https://www.learnpython.org/











<!--

-------------------------------------------------------

**NOT KALMAN**

Master C++ & Linux | Full Course 24.08
[SavvyNik](https://www.youtube.com/@SavvyNik)
https://www.youtube.com/watch?v=VXvPpPCF7E0

![image](https://github.com/user-attachments/assets/1a8707f6-3b05-4315-8d29-86172e572a14)



(NOT KALMAN) Yolov8 object tracking 100% native | Object detection with Python | Computer vision tutorial
[Computer vision engineer](https://www.youtube.com/@ComputerVisionEngineer)
https://www.youtube.com/watch?v=uMzOcCNKr5A

![image](https://github.com/user-attachments/assets/63fb6de9-d96e-48b9-95f7-d05f93ee0a5e)

-->

## 5 Navigation (vectornav)

https://www.vectornav.com/resources/inertial-navigation-primer 


