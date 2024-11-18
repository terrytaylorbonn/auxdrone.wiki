24.1114

![image](https://github.com/user-attachments/assets/a1b0eadd-0cef-4531-b63f-a7b848918d98)


<br>

This wiki is organized by epics. Tech details (lab notes) are on the [gdrive](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm).
 

- **["GET A JOB" EPIC](GET-A-JOB-EPIC)**. I started this epic in Sept 2024: 
  - [The goal](The-goal)
  - **[Demo deployments](Demo-deployments)** (on ZiptieAI.com/org/net)
  - [1 APIs / API docs](1-APIs-and-API-docs) ([Gdrive](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1))
    - [1.1b Django](1.1b-Django) 
  - [2 AWS](2-AWS) ([Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO))
  - [3 Code](3-Code) ([Gdrive](https://drive.google.com/drive/folders/1gyG6wro13TIKs88v4bslll_FmlghzKFD)) (Git/Swagger/JavaScript/Python/CICD)

- **[AI DRONE EPICS](AI-drone-overview)**. I worked on epics 1-8 from Sept 2023 to Sept 2024 focusing on:
  - General AI
  - Drone simulation 
  - FPV and Pixhawk drone builds
  - Drone AI / autonomous flight (I flight tested a Pixhawk drone with Jetson Nano using object recogition with Pymavlink for flight control inputs) 
  - [ziptieai.com](https://ziptieai.com/) (AI drones main site; Jekyll, outdated; github ttbiz2), [docs.ziptieai.com](https://docs.ziptieai.com/) (AI drones docs; ReadTheDocs (Sphinx); github ttbonn), [Youtube](https://www.youtube.com/playlist?list=PLmnFkPProsgNIudvrzATlQk4UHZL5kDlg) (first draft) 


New stuff:
<!-- - *(WIP) 24.1104 1_#108_()_django_react_TIM_v01_24.1105.docx Django & React Web App Tutorial - Authentication, Databases, Deployment & More... [Tech With Tim](https://www.youtube.com/@TechWithTim) https://www.youtube.com/watch?v=c-QsfbznSXI* -->

- *24.1114 [Demo deployment](https://github.com/terrytaylorbonn/auxdrone/wiki/Demo-deployments) **[https://django.ziptieai.net](http://django.ziptieai.net/)** ([#120](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)) (Django on EC2 with ziptieai.net subdomain and SSL)*
- *24.1113 [Demo deployment](https://github.com/terrytaylorbonn/auxdrone/wiki/Demo-deployments) **[https://free.ziptieai.net](https://free.ziptieai.net/)** [#234](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) (EC2 nodejs with ziptieai.net subdoman and SSL)*
- *24.1105 Excellent NextJS/React from Traversy ([1_#106_(OK)_nextjs_react_TRAVERSY_v01_24.1104.docx](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)).*
- *24.1102 Great nestjs tutorial ([1_#101_(OK)_nestjs_v02_24.1102.docx](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)) from Dave Gray, all worked.*
- *24.1029 Sandbox with Swagger, LightSail (AWS), npm, etc ([swagger.ziptieAI.net/api-docs (sandbox) #227b](https://swagger.ziptieai.net/api-docs/)).*
- *24.1022 [Kalman tutorial (WIP)](https://github.com/terrytaylorbonn/auxdrone/wiki/Kalman-tutorial)*


<br> <br> 

---

#### Why a wiki with docx's on a gdrive? 

I've never found a big-picture step-by-step overview of how to get started building and flying (autonomous AI) drones. The closest thing I found was the original Youtube playlist that was the starting point for [SITL (simulation)](Part-10-SITL). It took me almost 2 months to get through that simulation **and document all the details** (the Youtube videos were almost 5 years old; there were a lot of problems). But it was a start. 

After that I (and more importantly Youtube AI algorithms) scoured Youtube for any **related** demos that I could get working (determining what "related" was was not easy). I documented what I did in the docx's (Word files) and put them on the gdrive. I created this Wiki as a big-picture overview (of the core instructions in the docx's). Low-level hands-on experience was critical for understanding the big picture concepts. I reorganized this Wiki at least 20 times (I use wiki because I can easily reorganize the wiki site and its very easy to use). 

This ecosystem (Youtube demos, docx's, Wiki, along with Youtube/Google AI search and sites like StackOverflow) made it possible for a lone wolf like myself to succeed in getting all of this running. As for building actual drones, Amazon with its one-day delivery, product rating system, and AI search algorithms was key. All-in-all it was a lot more of a challenge than you would think just by looking at this rough-draft wiki and the gdrive docx's (basically rough lab notes that provide very accurate and detailed instructions).  

Note: Lab notes are not user docs. And transforming them into user docs takes time. After hacking away at some strange problem and documenting everything I did in docx lab notes (maybe for several days), separating the wheat (what fixed the problem) from the chaff (without losing a single grain of invaluable wheat) is not simple. This invariably involves replicating the original tests. I have replicated the [core SITL doc (10.1)](10.1-SITL-core) instructions on a clean Linux partition at least 5 times. The effort to replicate the build process for an autonomous AI drone is (at least for now) is currently not planned.