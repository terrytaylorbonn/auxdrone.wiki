24.1026 

<br>

The goal of this tutorial is to create the material a reader needs to get started hands-on with Kalman filters ASAP.  With a minimum of text and a maximum of useful content. If a reader gets hands-on experience and understands the core concepts ASAP, then the subject becomes really interesting (and addictive). Any mistakes I have made or misconceptions I have about the tech details I will figure out with time (I am doing this with no assistance and no previous Kalman filter experience). If I was creating this material for a customer, the latest working version would always be available internally (perhaps on a wiki like this one) for constant feedback/review. After many revisions, rewrites, and expert approvals, I would then publish the first public version with professional quality text and graphics. 

I have created **(WIP)** the following 4 docs ([gdrive](https://drive.google.com/drive/folders/1mIe-s-P9aOe31bGsq_tpfvvilDis7_Zy)) that attempt to explain from a unique perspective (and with hands-on examples) how Kalman filters work (based on my limited understanding):
- **(FIRST DRAFT) 1_Kalman_demo_1_(Becker)_.docx**. Hands-on basic demo part 1 (constant velocity, short time interval; based on Becker). Uses the demo to help you grasp the concepts.
- **(TODO) 2_Kalman_concepts_(Becker)_.docx**. Concepts (based on Becker) focusing more on how the algorithms work. Much of this I still struggle with, not sure of the content.
- **(TODO) 3_Kalman_demo_2_(Becker)_.docx**. Hands-on basic demo part 2 (with acceleration, longer time interval; based on Becker).
- **(WIP) 4_Kalman_python_notebooks_overview_(Labbe)_.docx**. Overview of python notebook demos (excellent material, extensive) (based on Labbe). This worked well on my PC. Its more about using the API.

Note: The examples used in doc 1 are based on a demo and a book from Becker. The demo for some reason does not match the book, and I would have done the example differently. But at least for now I use his demo code (I rearranged things a bit and added many comments) and many of his diagrams.

<!-- - *The docs above are based on materials from my old chaotic Kalman wiki page [Kalman KK](20-Kalman-KK).*
 and my old doc [20.1_35_kalman_cpp_monk_v10_24.0829.docx](https://drive.google.com/drive/folders/1mIe-s-P9aOe31bGsq_tpfvvilDis7_Zy) -->

<br> 

## (FIRST DRAFT) 1_Kalman_demo_1_(Becker)_.docx (24.1023)

This doc is Based on a step-by-step demo from [CppMonk](https://www.youtube.com/@cppmonk3731) (Carlos Becker) ([Git](https://github.com/cbecker/kalman_python_cpp), [Video](https://youtube.com/watch?v=m5Bw1m8jJuY&list=PLvKAPIGzFEr8n7WRx8RptZmC1rXeTzYtA&index=3)) which discusses
- Ch 1 "Gist" of the Kalman filter (my understanding)
- Ch 2 Running the Becker demo code 
- Ch 3 Code (and plot / console output) analysis
- Ch 4 Tuning the Kalman filter

![image](https://github.com/user-attachments/assets/5c7fbdee-0243-4642-81ad-5a2faae75d7f)


<!-- +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
**What's the "gist"?**

Note: All of the bell curves below have the same area under the curve (but some are shown with smaller area to avoid taking up too much page space).

#### 1 Green bell curve (sensor)

- The bell curve is for a sensor. The sensor is not perfect (and/or the conditions the sensor is operating in are not perfect). 
  - if the real value (whatever it happens to be) is in the center (u) then  
  - the X axis is the measured values (The lesser the width of the bell curve the more accurate the sensor) and 
  - the Y axis is probability of a measured value 

In this demo that green bell curve is very narrow.

![image](https://github.com/user-attachments/assets/39f3293f-ae79-481c-808c-3931684fba79)

- The red Dots represent actual measurements. The problem is When you only have a few of these measurements you dont have enough to determine where the center of the bell curve is (the real value). 

#### 2 Orange bell curve (initial guess)

- you start off with a bell curve that is your best guess of 2 things 
  - The real value (center of the curve)
  - Your confidence in that value (width of the curve)

In this demo that curve is wide and starts (as time t=0) at 
- x (u) = 0 (a good guess because the real value = 0) and 
- v = 1.0 (actual is 0.5) (after 10 loops at .1 sec per loop, our guess is that x = 1; its actually .5)

![image](https://github.com/user-attachments/assets/04a3b39d-41fa-4c25-af7a-2b835440c254)

#### 3 blue

- this is our prediction of where x is at every loop (dt= 0.1).
- calculated for each dt based on several equations
- it starts out about the same as the orange, but gradually gets wider at each loop

![image](https://github.com/user-attachments/assets/4a9b0569-7ede-4e8b-97ea-412f25b09ce0)

#### 4 locations of blue relative to original orange after 10 loops (1 sec)

- and its gradually moving at the assumed speed of 1 (the real = .5). so after 10 loops (1 sec) it has moved 1 on x.

![image](https://github.com/user-attachments/assets/747a3217-9329-408a-8aff-b966c0f4957b)

#### 5 Accuracy of the sensor in this demo (way too high!!)

In this demo, the accuracy of the sensory is ~1/20 the width of the orange/blue curves.
This makes little sense to me, and confused me quite a bit. 
I think normally the idea is that it takes many measurements to gradually determine accurately the real value.
In any case, my goal here is to explain what you would do hands-on.
Maybe i will change this later.

- the width of the sensor relative to orange blue is very narrow. (the area under each graph should be the same... but the green would be too tall and take up a whole page!!).



![image](https://github.com/user-attachments/assets/10bb09ed-f639-439c-9286-f7585a62f0ec)

#### 6 measurement


So after the measurement, the blue prediction bell curve looks basically like the green one.
- After a single measurement we are on target (I dont think thats an optimal demo... but a demo is still better than nothing or trying to understand by wading through long lists of equations or theoretical discussions.)
- Green measurement just about .5 (there is some add simulated noise).
- Kalman algorithms "nudge" the current estimate from 1 to ~0.7 (the estimate is closer to the measurement in the next measurement at loop 20).

![image](https://github.com/user-attachments/assets/d87da316-5bce-47c1-a68a-22a5eae49972)

In any case, the demo as it is gets you started.
 You could tweek it to make it more realistic.


- All measurement values, even the rare ones (sometimes mistakenly referrred as "bad" measurements"), are important, because they are all part of **the bell curve of measurements we should be getting when the red line is on target** 

The following shows the x plots over time (x = 10 at 1 sec).
- left: R=.1 (the narrowness of the green bell curve). default setting for this demo.
- right: R=.4. For demo 2 (doc 3) I might use R=.7. 

![image](https://github.com/user-attachments/assets/18855218-2403-401f-a732-3ef71561bdff)

-->

<br> 





## (TODO) 2_Kalman_concepts_(Becker)_.docx (24.1023)

Will be based on [kalmanfilter.net](https://kalmanfilter.net/kalman1d.html) (also from Carlos Becker?) but 
- leaves out the many many confusing equation derivations
- references the results from the doc 1 demo
- will try to make an intuitive analysis of the equations

![image](https://github.com/user-attachments/assets/82830312-e256-4f0c-bccb-656c8fc28449)

<br> 

## (TODO) 3_Kalman_demo_2_(Becker)_.docx (24.1023)

Adds more hands-on tests.

![image](https://github.com/user-attachments/assets/9a9398f5-112a-414f-9352-3c7b24c7e3c0)

<br> 

## (WIP) 4_Kalman_python_notebooks_overview_(Labbe)_.docx (24.1023)

Will be based on a great [Python notebook](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) from R. Labbe.

My old doc from 2 months ago: [20.1_32_kalman_rlabbe_v06_24.0902.docx](https://drive.google.com/drive/folders/1mIe-s-P9aOe31bGsq_tpfvvilDis7_Zy)

![image](https://github.com/user-attachments/assets/71e4e56a-f00b-4c7c-b740-7d8bcca7f20e)

![image](https://github.com/user-attachments/assets/00a9a1fd-a04d-444a-93d2-422c30090afc)

