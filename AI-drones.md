25.0126 (24.1231) [Doc URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-doc-deployments) [Stack URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Stack-deployments) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), [Git](https://github.com/terrytaylorbonn?tab=repositories)



This page summarizes my AI drone experience.
- Sep '23: AI/drones in Kyiv.
- Spring '24: Test flying drones in my kitchen.
- Summer '24: Successful flight test of AI drone.
- Late summer '24: The autonomous seeker drone.
- Sep '24: Back to APIs.

<br>

### Sep '23: AI/drones in Kyiv
- The customer product I was working on was reorganized (my contract was not renewed).
- I then studied [AI](13.6-AI-Study) by doing examples.
- While in Kyiv, I started exploring [drone simulation (SITL)](Part-10-SITL).

<br>

### Spring '24: Test flying drones in my kitchen.
After returning the US, I started to work on AI on 3 main platforms:
- Linux
- Jetson Nano
- PI4/5

I also started to explore the quadcopter ecosystem (simulation, construction, flying, firmware, etc). My goal was to quickly build a carrier for the Nano or PI4/5. I spent a few months learning how to build and fly [Pixhawk](5.1-Flight-1-indoor-test) and [FPV](Part-3-SBeeF405-BF) drones (the following show my initial flight tests; peforming these in my kitchen was my own idea).  

![image](https://github.com/user-attachments/assets/c5146a09-118c-49e0-91e4-a14604878903)  ![image](https://github.com/user-attachments/assets/2911b942-42fa-4729-a7d2-bbab2745d3f6)




<br>

### Summer '24: Successful flight test of AI drone
In the summer of 2024, just before a trip to Kyiv, I got basic object recog with jetson nano and flight control with pymavlink [tested](https://github.com/terrytaylorbonn/auxdrone/wiki/8a.3-Field-build-test) in my local park in the USA. In this [video](https://drive.google.com/file/d/1-6VjV4IWqmLufwK3L3T3u-JGvlRBZUGo) the drone is parked a few meters above ground and
- I walk in front of camera
- The Jetson Nano (AI computer) recognizes me as human
- The Nano uses Pymavlink to command the copter to land

[![image](https://github.com/user-attachments/assets/c1a193a6-b115-4462-9255-857c2569e3cd)](https://drive.google.com/file/d/1-6VjV4IWqmLufwK3L3T3u-JGvlRBZUGo/edit)

A simple demo, but it took quite a while to get it all running with a startup that used no computer connection. Expanding on this would have been relatively easy.

<br>

### Late summer '24: The autonomous seeker drone 

While in Kyiv I started research for building my own [autonomous seeker drone](https://github.com/terrytaylorbonn/auxdrone/wiki/15.1-AI-Kamikadze) (focused most efforts on [Kalman filters)](Kalman-tutorial). My goal was to find a (volunteer) job in Ukraine with a drone builder (Western NGO or Ukrainian).

<!-- But did not want to invest my own time in this without a team for support. In any case, my thinking on this:
- Fiber optic is great, but has limitations. 
- Get the fiber optic drone to a location, where it sits and scans. Sits because moving around would exhaust the fiber.
- Then if the connection is lost or the drone spots a target, 
  - you fly manually to hit the target wiht teh fiber connection
  - if connection is lost drone goes into autonomous seeker mode.
    - It drops the extra weigth (and center-of-gravity + aerodynamic annoyances caused by the fiber spool)
    - Uses AI object recognition to track target
    - uses Kalman to predict future location of object (only needed for fast targets, like other drones)
    - used PID to steer itself optimally to the predicted intercept point
About the last 2 bullets above:
- [Kalman tutorial (WIP)](https://github.com/terrytaylorbonn/auxdrone/wiki/Kalman-tutorial). The Kalman filter predicts the route of the target. I did a bit of research into this. Very interesting algorithms. I tested in python notebooks.
- [PID](https://github.com/terrytaylorbonn/auxdrone/wiki/PID) (TODO). The PID determines what input to send to the drone control surfaces to hit the target (enemy drone, vehicle, etc.) at the predicted future location.  -->


<br>

### Sep '24: Back to APIs

<!-- Being an absolute newbie in both of the last 2 bullets above, I'd need a team for support and lots of free time. I had neither (need a paying job). in any case, the key to stay at the forefront of the development is the control SW algorithms. The fiber optic spool and basic electronics is something the Chinese will take over quickly (you cant compete with them; I worked there for years, speak and read the language quite well; what they are not good at is full systems engineering). -->

After returning to the US, I decided to focus on API/API-doc dev because of the following: 
- Better job prospects.
- Higher productivity. I was spending the majority of my time with AI drones not exploring AI and autonomous fly (as originally planned), but rather hacking around to find solutions to low level drone hardware/firmware problems. Originally the drone was supposed to be just the carrier platform for the AI, but instead had become itself the focus of my efforts. 
- I needed to move to a better AI companion computer than the Jetson Nano. The logical step up was the Orin Nano. However, the web reviews for the Orin Nano were not good (a lot of posts talked in detail about how the complexity of configuring the operating system was even worse than the Jetson Nano).



<!-- ===============================================================================  --> 
<!-- ===============================================================================  --> 
<!-- ===============================================================================  --> 

<!-- 

A few of the reasons:
- **Complexity of the Orin AI computer**. The Nano did not have enough power, but the Orin (the next step up) had a reputation for being extremely difficult to work with (even more than the Nano).
- **Job search with Western companies.** Several interviews but no prospective job. The feedback about my qualifications renewed my interest in programming.
- **Job search with Ukrainian-based NGOs.** The reality of Ukraine started to sink in after some personal experiences and after following independent Ukrainian language bloggers and investigative reporters for over a year:
  - Ukrainian corruption is endemic.
  - Ukraine will lose the war.
  - Ukraine as a sovereign state could possibly cease to exist (Russia may continue to advance possibly to Kyiv and beyond).
  - Drones will come from the West (the Ukrainian government has better things to do than fund Ukrainian development of drones).


- **Autonomous seeker drone challenges**. I'd prefer to have some kind of drone job before dedicating the time and effort to build an autonomous seeker drone. 


### The reality of Ukraine
I was inspired to pursue drones while visiting war-time Ukraine. But the reality started to slowly sink in especially after I started following a few well-known Ukrainian bloggers who reported on the not-so-glorious side of Ukraine:
- **Ukrainian corruption**. I started to understand magnitude and pervasiveness of the corruption.
- **Ukraine will lose the war**. The leadership was never committed to winning. They refused the offer of lend/lease. There has been no mobilization. The main focus has been the siphoning of foreign aid. The government (from top to bottom) and the military leadership is primarily concerned with personal enrichment. Meanwhile, the Ukrainian heroes on the front lines are dying off.
- **Ukraine as a sovereign state could possibly cease to exist**. Russia may continue to advance (to Kyiv). There is no Ukrainian national guard (the civilians, who overwhelmingly are or were pro-war, are not being armed). Even Ukraine's #1 blogger Sternenko, whose videos mock the Russians as being subhuman "orks" and claim Ukraine will win because they occupy the moral high ground, released an Xmas day video titled ["Ukraine is headed toward defeat in 2025. Russian plans and our internal problems"](https://youtu.be/c2ApLX-kGkU?t=194). He apologized many times before his loyal audience for (very belatedly) stating the obvious.
- **Drones will come from the West**. Ukraine has very talented engineers. But the Ukrainian government has withheld stable funding for the urgently required drones (while funding a massive army of government employees and peacetime infrastructure projects (that are rife with kickbacks)). 


-->

