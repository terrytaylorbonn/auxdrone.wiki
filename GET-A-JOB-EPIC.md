24.1124 [(Gdrive)](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm)

"GET A JOB" EPIC has been renamed to [API sandbox](https://github.com/terrytaylorbonn/auxdrone/wiki/API-sandbox).


<br>


API sandbox "deliverables" include:
- [Demo (web) deployments](https://github.com/terrytaylorbonn/auxdrone/wiki/Demo-deployments)
- [Git repos](https://github.com/terrytaylorbonn)  
- [Gdrives](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm) (containing detailed documentation)

<!-- - This [wiki](https://github.com/terrytaylorbonn/auxdrone/wiki/Home) 
- 
-->


<br>

API sandbox wiki pages and gdrives are organized into 3 main parts:
- [1 APIs / API docs](1-APIs-and-API-docs) ([gdrive](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)). 
  - APIs: Django, Flask, FastAPI, Netlify, Nextjs, Nestjs, Nodejs. 
  - Deployment (not AWS): Gitbook, Railway, Scalar, Pythonanywhere, NGROK.
  - API docs: Swagger, Sphinx, Swashbuckle.  
- [2 AWS](2-AWS) ([gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)). ec2, Lightsail, S3, Amplify, EBS, ECS, Fargate, AppRunner, Lambda.
- [3 Code](3-Code) ([gdrive](https://drive.google.com/drive/folders/1gyG6wro13TIKs88v4bslll_FmlghzKFD)). Git, Swagger, Python, JavaScript, Typescript, CI/CD. 


<!-- 

 ![image](https://github.com/user-attachments/assets/da4c9890-b17d-4f14-803c-a3b6816ddc94)

Content organization: 

![image](https://github.com/user-attachments/assets/93734dc8-d6d9-4047-926b-9dfaeb0e6784)

I chose AWS because 
- AWS is a great deployment platform
- AWS CodeCatalyst is a great CI/CD tool
- I am studying for the AWS developer associate certification (multiple choice test, no hands-on)


![image](https://github.com/user-attachments/assets/26e0fc49-d7cb-4000-84fe-c9af99a38a84)

-->



<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>

------------------


This part provides 
- A refresher on the latest API / API-doc tools (that I have not used before). 
- A big-picture hands-on presentation of API/API-doc topics (which I could not find anywhere).
<!--  (in the future I will maintain an *"obfuscated minimized digital twin"* as a demo of previous projects). 
*(this epic shares the wiki with my ZiptieAI autonomous drone project)*

- APi doc demos on my resume (the API docs I worked on in previous contract jobs were limited access). 

-->


###  Example demo

[Demo #220](https://github.com/terrytaylorbonn/auxdrone/wiki/Demo-deployments#2-ziptieai-subdomains) (WIP) is currently the most complete demo. 

#### Deployment
![image](https://github.com/user-attachments/assets/88333bbb-6c67-41f8-ab59-df8bd05ab2de)

#### Code (WIP) 
Demo #220 code includes the following: 
- Git repo [AWS-Deployment](https://github.com/terrytaylorbonn/AWS-Deployment)
- Swagger (auto-generated, added manually to code, or created manually (editing a swagger file))
- Python (WSGI/Django)
- CI/CD setup (future)

![image](https://github.com/user-attachments/assets/5487405a-86b3-4611-b21f-4c48aba19022)

#### Docs
[2_#220_(OK)\_django_deploy_to_ec2_ziptieai.net_ssl_LEGION_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) (draft) 

![image](https://github.com/user-attachments/assets/475eaa4f-06b9-4959-8323-ac0b96123921)

Left below is a diagram that shows the configuration (numbering matches the TOC above). 

![image](https://github.com/user-attachments/assets/8168d5a6-945f-40cb-a75b-e427562a3544) ![image](https://github.com/user-attachments/assets/539ab062-e025-4f9c-9254-82116b2c98bf)

#120 is a combination of several docs (the original LEGION demo, ChatGPT directions, and SSL setup instructinos from #234). 

![image](https://github.com/user-attachments/assets/a70ac613-cb87-4717-b106-2ace0b46c833)



<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br> 

----------



24.1124 [(Gdrive)](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm)

<br>

<!-- 
*[(notes)](63.X-Notes)*

# EPIC 6 – "Get a job" 

Building AI drones ([epics 1-8](https://github.com/terrytaylorbonn/auxdrone/wiki/AI-drone-overview), Sept 2023 to Sept 2024) was a rewarding experience. But there were challenges: 
- Chinese quality components (what my budget allowed).
- Open source SW.
- Companion (AI) computers (Jetson Nano, Raspberry PI). 
- **Finding a drone job.**  
<br>
## Current "Get a job" epic
-->


This is the latest part of this wiki (WIP started in Sept 2024): 
- [The goal](https://github.com/terrytaylorbonn/auxdrone/wiki/The-goal)
- [Demo deployments](Demo-deployments) 
  - Main focus is on basic AWS deployments with ziptieai.xxx subdomains  + SSL.
  - Future deployments will focus on "filling out" with more advanced (1) APIs and (2) swagger docs. 
- [1 APIs / API docs](1-APIs-and-API-docs)
  - Create the basic APIs/docs using tools like NodeJS, FastApi, etc on localhost. 
  - Deployments on non-AWS sites (PythonAnywhere, Railway, etc) without a custom subdomain. 
- [2 AWS](https://github.com/terrytaylorbonn/auxdrone/wiki/2-AWS) (AWS is the main public platform of interest)
- [3 Code](https://github.com/terrytaylorbonn/auxdrone/wiki/3-Code) (GIt/Swagger/Python/Javascript/CICD) 

<!--
This "get a job" epic focuses on:
- **[Demo and sandbox sites](Demo-and-sandbox-sites)**
- **(1) [APIs / API docs](APIs-and-API-docs)** ([gdrive](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)). Creating APIs / API docs on localhost.
- **(2) [AWS](AWS)** ([gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)). 
  - 2.1 Preparation for AWS DVA-C02 Certified Developer Associate Exam
  - 2.2a Web APIs / API doc AWS demos
  - 2.2b General AWS demos
  - 2.4 CodeCatalyst
- **(3) [Code examples](Python)** ([gdrive](https://drive.google.com/drive/folders/1gyG6wro13TIKs88v4bslll_FmlghzKFD)). 
  - Swagger (OpenAPI spec)
  - Python
  - JavaScript
-->



<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>

----

# NOTES

### Recent past activities
- 2023 4th quarter: AI, drone simulation.
- 2024 1st half: AI drones. I successfully built and flew an AI drone without assistance. Along the way I mastered quite a bit of AI/drone tech. 


<!-- [Epic 6 Project management](Epic-6-Project-management) added (includes **[APIs/SDK docs](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-63-APIs)**.* -->

*Recommended recent links of interest:*
- *24.1013 [Epic 6 "Get a job"](Epic-6-Get-a-job). My focus for the foreseeable future.* 
  - *[AWS](Part-62-AWS).*
    - *[**62.1 Learning approach / DVA-C02**](https://github.com/terrytaylorbonn/auxdrone/wiki/61.0-DVA-C02)*
    - *[62.2 Completed demos (videos)](Part-62-Cloud-Python) (demos I've done on my AWS account)*
    - *[62.4 CodeCatalyst OK](Part-62.4-AWS-Code-Catalyst) (awesome AWS CI/CD tool.. 3/3 demos worked on my aws)*
  - *[Python / Javascript](Part-62b-Python) (TODO).*
  - *[APIs / API docs](Part-63-APIs).*

<!-- - *[62.5 AWS Patterns](Part-62.5-AWS-Patterns) (My future intro via examples to AWS, after I have learned more ropes...)* -->

- *24.1014 [62.4 AWS CodeCatalyst](Part-62.4-AWS-Code-Catalyst). With no prior experience, deployed 2 CI/CD pipelines in one day. Awesome tool.*





https://youtu.be/FIQTPo359D8?list=PLzde74P_a04d1roElg9DPWm5Bmavhi_97&t=372

![image](https://github.com/user-attachments/assets/8a166942-d2eb-482c-85ce-84588d26ea19)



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


-->



<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>

------------------


This part provides 
- A refresher on the latest API / API-doc tools (that I have not used before). 
- A big-picture hands-on presentation of API/API-doc topics (which I could not find anywhere).
<!--  (in the future I will maintain an *"obfuscated minimized digital twin"* as a demo of previous projects). 
*(this epic shares the wiki with my ZiptieAI autonomous drone project)*

- APi doc demos on my resume (the API docs I worked on in previous contract jobs were limited access). 

-->


###  Example demo

[Demo #220](https://github.com/terrytaylorbonn/auxdrone/wiki/Demo-deployments#2-ziptieai-subdomains) (WIP) is currently the most complete demo. 

#### Deployment
![image](https://github.com/user-attachments/assets/88333bbb-6c67-41f8-ab59-df8bd05ab2de)

#### Code (WIP) 
Demo #220 code includes the following: 
- Git repo [AWS-Deployment](https://github.com/terrytaylorbonn/AWS-Deployment)
- Swagger (auto-generated, added manually to code, or created manually (editing a swagger file))
- Python (WSGI/Django)
- CI/CD setup (future)

![image](https://github.com/user-attachments/assets/5487405a-86b3-4611-b21f-4c48aba19022)

#### Docs
[2_#220_(OK)\_django_deploy_to_ec2_ziptieai.net_ssl_LEGION_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) (draft) 

![image](https://github.com/user-attachments/assets/475eaa4f-06b9-4959-8323-ac0b96123921)

Left below is a diagram that shows the configuration (numbering matches the TOC above). 

![image](https://github.com/user-attachments/assets/8168d5a6-945f-40cb-a75b-e427562a3544) ![image](https://github.com/user-attachments/assets/539ab062-e025-4f9c-9254-82116b2c98bf)

#120 is a combination of several docs (the original LEGION demo, ChatGPT directions, and SSL setup instructinos from #234). 

![image](https://github.com/user-attachments/assets/a70ac613-cb87-4717-b106-2ace0b46c833)



<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br> 

----------



24.1124 [(Gdrive)](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm)

<br>

<!-- 
*[(notes)](63.X-Notes)*

# EPIC 6 – "Get a job" 

Building AI drones ([epics 1-8](https://github.com/terrytaylorbonn/auxdrone/wiki/AI-drone-overview), Sept 2023 to Sept 2024) was a rewarding experience. But there were challenges: 
- Chinese quality components (what my budget allowed).
- Open source SW.
- Companion (AI) computers (Jetson Nano, Raspberry PI). 
- **Finding a drone job.**  
<br>
## Current "Get a job" epic
-->


This is the latest part of this wiki (WIP started in Sept 2024): 
- [The goal](https://github.com/terrytaylorbonn/auxdrone/wiki/The-goal)
- [Demo deployments](Demo-deployments) 
  - Main focus is on basic AWS deployments with ziptieai.xxx subdomains  + SSL.
  - Future deployments will focus on "filling out" with more advanced (1) APIs and (2) swagger docs. 
- [1 APIs / API docs](1-APIs-and-API-docs)
  - Create the basic APIs/docs using tools like NodeJS, FastApi, etc on localhost. 
  - Deployments on non-AWS sites (PythonAnywhere, Railway, etc) without a custom subdomain. 
- [2 AWS](https://github.com/terrytaylorbonn/auxdrone/wiki/2-AWS) (AWS is the main public platform of interest)
- [3 Code](https://github.com/terrytaylorbonn/auxdrone/wiki/3-Code) (GIt/Swagger/Python/Javascript/CICD) 

<!--
This "get a job" epic focuses on:
- **[Demo and sandbox sites](Demo-and-sandbox-sites)**
- **(1) [APIs / API docs](APIs-and-API-docs)** ([gdrive](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)). Creating APIs / API docs on localhost.
- **(2) [AWS](AWS)** ([gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)). 
  - 2.1 Preparation for AWS DVA-C02 Certified Developer Associate Exam
  - 2.2a Web APIs / API doc AWS demos
  - 2.2b General AWS demos
  - 2.4 CodeCatalyst
- **(3) [Code examples](Python)** ([gdrive](https://drive.google.com/drive/folders/1gyG6wro13TIKs88v4bslll_FmlghzKFD)). 
  - Swagger (OpenAPI spec)
  - Python
  - JavaScript
-->



<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>

----

# NOTES

### Recent past activities
- 2023 4th quarter: AI, drone simulation.
- 2024 1st half: AI drones. I successfully built and flew an AI drone without assistance. Along the way I mastered quite a bit of AI/drone tech. 


<!-- [Epic 6 Project management](Epic-6-Project-management) added (includes **[APIs/SDK docs](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-63-APIs)**.* -->

*Recommended recent links of interest:*
- *24.1013 [Epic 6 "Get a job"](Epic-6-Get-a-job). My focus for the foreseeable future.* 
  - *[AWS](Part-62-AWS).*
    - *[**62.1 Learning approach / DVA-C02**](https://github.com/terrytaylorbonn/auxdrone/wiki/61.0-DVA-C02)*
    - *[62.2 Completed demos (videos)](Part-62-Cloud-Python) (demos I've done on my AWS account)*
    - *[62.4 CodeCatalyst OK](Part-62.4-AWS-Code-Catalyst) (awesome AWS CI/CD tool.. 3/3 demos worked on my aws)*
  - *[Python / Javascript](Part-62b-Python) (TODO).*
  - *[APIs / API docs](Part-63-APIs).*

<!-- - *[62.5 AWS Patterns](Part-62.5-AWS-Patterns) (My future intro via examples to AWS, after I have learned more ropes...)* -->

- *24.1014 [62.4 AWS CodeCatalyst](Part-62.4-AWS-Code-Catalyst). With no prior experience, deployed 2 CI/CD pipelines in one day. Awesome tool.*





https://youtu.be/FIQTPo359D8?list=PLzde74P_a04d1roElg9DPWm5Bmavhi_97&t=372

![image](https://github.com/user-attachments/assets/8a166942-d2eb-482c-85ce-84588d26ea19)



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


<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>


24.1116 [(Gdrive)](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm)

<br>

<!-- 
*[(notes)](63.X-Notes)*

# EPIC 6 – "Get a job" -->

Building AI drones ([epics 1-8](https://github.com/terrytaylorbonn/auxdrone/wiki/AI-drone-overview), Sept 2023 to Sept 2024) was a rewarding experience. But there were challenges: 
- Chinese quality components (what my budget allowed).
- Open source SW.
- Companion (AI) computers (Jetson Nano, Raspberry PI). 
- **Finding a drone job.**  



<br>


## Current "Get a job" epic

This epic is a WIP (started in Sept 2024): 
- [The goal](https://github.com/terrytaylorbonn/auxdrone/wiki/The-goal)
- [Demo deployments](Demo-deployments) 
  - Main focus is on basic AWS deployments with ziptieai.xxx subdomains  + SSL.
  - Future deployments will focus on "filling out" with more advanced (1) APIs and (2) swagger docs. 
- [1 APIs / API docs](1-APIs-and-API-docs)
  - Create the basic APIs/docs using tools like NodeJS, FastApi, etc on localhost. 
  - Deployments on non-AWS sites (PythonAnywhere, Railway, etc) without a custom subdomain. 
- [2 AWS](https://github.com/terrytaylorbonn/auxdrone/wiki/2-AWS) (AWS is the main public platform of interest)
- [3 Code](https://github.com/terrytaylorbonn/auxdrone/wiki/3-Code) (GIt/Swagger/Python/Javascript/CICD) 

<!--
This "get a job" epic focuses on:
- **[Demo and sandbox sites](Demo-and-sandbox-sites)**
- **(1) [APIs / API docs](APIs-and-API-docs)** ([gdrive](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)). Creating APIs / API docs on localhost.
- **(2) [AWS](AWS)** ([gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)). 
  - 2.1 Preparation for AWS DVA-C02 Certified Developer Associate Exam
  - 2.2a Web APIs / API doc AWS demos
  - 2.2b General AWS demos
  - 2.4 CodeCatalyst
- **(3) [Code examples](Python)** ([gdrive](https://drive.google.com/drive/folders/1gyG6wro13TIKs88v4bslll_FmlghzKFD)). 
  - Swagger (OpenAPI spec)
  - Python
  - JavaScript
-->



<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>

----

# NOTES

### Recent past activities
- 2023 4th quarter: AI, drone simulation.
- 2024 1st half: AI drones. I successfully built and flew an AI drone without assistance. Along the way I mastered quite a bit of AI/drone tech. 


<!-- [Epic 6 Project management](Epic-6-Project-management) added (includes **[APIs/SDK docs](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-63-APIs)**.* -->

*Recommended recent links of interest:*
- *24.1013 [Epic 6 "Get a job"](Epic-6-Get-a-job). My focus for the foreseeable future.* 
  - *[AWS](Part-62-AWS).*
    - *[**62.1 Learning approach / DVA-C02**](https://github.com/terrytaylorbonn/auxdrone/wiki/61.0-DVA-C02)*
    - *[62.2 Completed demos (videos)](Part-62-Cloud-Python) (demos I've done on my AWS account)*
    - *[62.4 CodeCatalyst OK](Part-62.4-AWS-Code-Catalyst) (awesome AWS CI/CD tool.. 3/3 demos worked on my aws)*
  - *[Python / Javascript](Part-62b-Python) (TODO).*
  - *[APIs / API docs](Part-63-APIs).*

<!-- - *[62.5 AWS Patterns](Part-62.5-AWS-Patterns) (My future intro via examples to AWS, after I have learned more ropes...)* -->

- *24.1014 [62.4 AWS CodeCatalyst](Part-62.4-AWS-Code-Catalyst). With no prior experience, deployed 2 CI/CD pipelines in one day. Awesome tool.*





https://youtu.be/FIQTPo359D8?list=PLzde74P_a04d1roElg9DPWm5Bmavhi_97&t=372

![image](https://github.com/user-attachments/assets/8a166942-d2eb-482c-85ce-84588d26ea19)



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
