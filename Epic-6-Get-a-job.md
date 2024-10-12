24.1011

# EPIC 6 – "Get a job"

Building AI drones was a rewarding experience. Now I need a job. :) Time to switch gears.

### Current activities

- 2024 4th quarter (NOW): Focusing on this epic which covers  
  - (62)  [AWS](Part-62-AWS). Preparing for DVA-C02 (I need a lot of prep). *The initial goal is not actually DVA-C02 (which is a multiple choice test of knowledge), but rather using DVA-C02 as a guide/vehicle for learning AWS (cloud general) core skills. This epic is "get a job", not "AWS" for a reason: Job would probably be documenting APIs. Cloud skills are supportive in that role. One reason I want to try to get this cert is I simply like working with AWS.*
  - (61) [Python](Part-62b-Python). Take a mid-level uni course Oct-Dec 2024.
  - (63)  [APIs](Part-63-APIs). The focus of my contracts for the past several years has been API documentation. 

### Recent past activities
- 2023 4th quarter: AI, drone simulation.
- 2024 1st half: AI drones. I successfully built and flew an AI drone without assistance. Along the way I mastered quite a bit of AI/drone tech. 

### Why the switch from AI drones

- You can do amazing things quickly in aws (unlike the drone world of chinese quality components and chaotic open source sw0.
- Getting a job (especially in Ukraine) building drones seems unlikely (too corrupt for one thing).
- Cant work remotely.
- The big problem with ai for drones is the enormous effort configuring the companion computer.
  - From what i have read, this has only gotten worse with the nvidia orin nano.

Would like to resume as a hobby in the future, but for now its "been there done that".


<br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br><br><br>
<br><br>
<br><br>
<br><br><br><br>
<br><br>
<br><br>
<br><br>
<br>
<br><br><br>
<br><br>
<br>
<br><br><br>
<br><br>
<br>
<br><br><br>
<br><br>
<br>
<br>

----

### CI/CD concepts (my focus)

#### Github-centric

The following is a very rough first draft diagram (my collage), showing CI/CD from my perspective **(what my focus is)**.  I will refine this diagram as I get more hands on experience.

![image](https://github.com/user-attachments/assets/330c1152-669b-4859-a5b9-f04570c022a5)


#### AWS-centric


This is also a good one. I'm very interested in AWS pipelines as the center.

![image](https://github.com/user-attachments/assets/0c72080d-d3d6-48b0-914c-8e2742079553)

### Diagrams

#### docx #108 Felix diagram

![image](https://github.com/user-attachments/assets/2c449c9c-0b0a-4445-9bb5-35715a2b37c1)



<br>
<br>
<br>

----

### Todo

- add to #108 Felix // NodeJS Swagger API Documentation Tutorial Using Swagger JSDoc [Maksim Ivanov](https://www.youtube.com/@satansdeer1) https://www.youtube.com/watch?v=S8kmHtQeflo

![image](https://github.com/user-attachments/assets/d8a9cd25-0958-4ed6-a821-d0339dbcd320)

- (check this out) AWS API Gateway, Lambda and DynamoDB | REST API easy explanation and implementation [Binod Suman Academy](https://www.youtube.com/@binodsuman) https://www.youtube.com/watch?v=Lg61ynrYCPw

- Unit Testing in Python [NeuralNine](https://www.youtube.com/@NeuralNine) https://www.youtube.com/watch?v=UL0opWf3DeM <br>
![image](https://github.com/user-attachments/assets/592033fe-03f3-4a37-9948-e73cae79b2a3)









<!-- =====================================================================================

The next 2 are the typical silly hyped POTS ("pie in the sky") diagrams.

https://testrigor.com/blog/what-is-cicd/

![image](https://github.com/user-attachments/assets/3437c94c-d7db-41ce-a2d2-6854ebc6afd8)

![image](https://github.com/user-attachments/assets/67f38ea9-5e6d-4c1c-94bb-2a413be78a41)


*This epic is a WIP.*

At this point you've learned the basic skills for building Ziptie AI drones. You've
- Built and flown a drone (epics 1-2)
- Added AI and autonomy (epics 3-5)

This epic 6 [(Gdrive)](https://drive.google.com/drive/folders/1EOvy3oSQ8TnBcoyCdfij9VwrzEvoKKkN) differs from epics 1-5 in that it focuses mainly on project management and end customer support topics. I describe these topics from my own conceptual framework of how they fit in with ZiptieAI drone building. 

*I go into a lot of detail about API documentation (see part (63) #2-4 below) because I've done a lot of API documentation in the past. My previous projects were not public, so here I demo various techniques for creating and publishing API docs.*

This epic focuses on the following topics:
- (61) [Project planning/docs (cms+conf/jira)](Part-61-Project-docs).  
  - Writing basic project plan docs (for a specific mission platform).
  - Using a CMS (content management system).
  - **Using Conflluence/Jira**. 
- **(62) [Git](Part-62-Git)**.
  - Storing on Git. 
  - Versioning (branches, merge).
  - Teamwork (Github).
- **(63) [API/SDK docs](Part-63-APIs)**.  *********************
  - #0 Configure API server platform and #1 Build API. The basics of creating APIs and using ("consuming") APIs. 
  - **#2 Generate front/backend "contract" docs (swagger, graphQL schema)**. Documenting how to use an API.
  - **#3 Publish "contract" docs (Swagger, API description to web)**. Publishing the API docs to a web server.
  - **#4 Test (using Postman, Swagger, etc.)**.
  - #5 Create / document SDKs. 
- (64) [End user (dev) docs](Part-64-End-user-docs). User Guides, Quick Starts, wikis, etc. Such docs that I have written in recent years have all been confidential, so I will post basic examples/templates.


- [21.1 Project docs (cms+conf/jira)](21.1-Project-docs).  
- [21.2 Git](21.2-Git). 
- [21.3 APIs (create, swagger, publish](21.3-APIs-create-swagger-publish). Basic aspects of APIs (you may not create API's but you might need to document them, and being able to use the basics of the dev tools for this is important). 
- [21.4 End user (dev) docs](21.4-End-user-docs). User Guides, Quick Starts, wikis, etc. Such docs that I have written in recent years have all been confidential, so I can't use my own recent work examples. But I will try to find something I can post.
![image](https://github.com/user-attachments/assets/6c70d504-ff05-4e17-8146-5139308a6283)


------------------

Following shows PM docs as of 24.0903 (WIP).

Note: My convention throughout this wiki is that Epics have multiple parts, each part with its own Gdrive dir. This Epic has everything in one dir, because there is not that much right now. That would probably change in the future (maybe not).


  ![image](https://github.com/user-attachments/assets/ba649d74-bea3-484e-830e-3e09c3ad771d)
-->
