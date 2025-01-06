25.0106 [(Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) 

![image](https://github.com/user-attachments/assets/a3693b94-6670-4e04-aa9c-435ca2f51279)


<br>

I started the API sandbox half of this wiki in September 2024 (the other half is for AI drones). 

The focus of this site is still API-docs (and to a limited extent APIs). But 
- It has grown to include **basic demos** of the surrounding ecosystem (knowledge that is very useful that I could not find elsewhere). This includes stacks, deployment, API management.
- Therefore this site in constant flux. But it is stabilizing and getting focused, and will eventually contain only relevent material (not tons of notes).
- Front-end (React, etc) is a focus because these could often be the delivery mechanism of API-docs to end users. 
- Most of my time is spent doing hands-on demos and documenting the details in the ms.word docx's in the [(Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) (these are my tech notes, not user guides).  
- These copy-cat demos will gradually be reorganized to fit the flow of this wiki (but that will take time). But the focus will remain the same.


<br>

## Overview
- [Goals](API-sandbox-goals). The main goal is provide a conceptual framework to organize my API/API-doc hands-on demos (my steps are documented in detail in ms.word docs on my [(Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)). 
  - [Stackoverflow survey 2024](Stackoverflow-survey-2024). The most popular tools and tech.
- [Deployments](Deployment-history). URL's of my deployed demos.
  - [Selected deployment examples](Selected-deploy-examples)
- ["AI"](AI). Raising productivity to a new level.

<br>

## Step-by-step dev
The basic idea is too organize content based on a general start-to-finish workflow that intros all the tech in a simple step-by-step fashion. 


- [1 APIs/API-docs](1-Dev-local) 
  - Creating APIs (REST, GraphQL) and API-docs on the local PC.
  - Tests with API tools (Swagger, Postman, etc).  
- [4 Stacks/frameworks](4-Front-end). The APIs/API-docs were created for the backend. Now need to be integrated into a complete stack. This part focuses on 
  - Base tech (HTML/JS/CSS).
  - Front ends (React, Vue, Angular, etc), what the end-user uses to access the backend.
  - Full stack (MERN).
  - Any other backend / server-side frameworks (Javascript, Python).
- [2 Deployment](2-Deploy). Deployment on remote hosts including
  - Dedicated hosting platforms (Netlify, Vercel, Render, etc).
  - AWS/GCP/Azure (also using Terraform).
  - CI/CD.
- [3 API management](3-API-management) (AWS, Gravitee.io, Kong, Kubernetes Gateway, Apigee, Mulesoft, IBM).
- [5 Other](5-Other) (Git, other AWS, etc).

<br>

*Diagram below shows new numbering (renumbering in wiki is an annoyance).*

![image](https://github.com/user-attachments/assets/0031937f-3dcd-4b89-8cfd-49c26cba5e7c)

<br><br>

![image](https://github.com/user-attachments/assets/d5e08fd1-16c8-40b2-be79-0515c115248b)





<!-- ##############################################################################

## Finally 
- [5 Other](https://github.com/terrytaylorbonn/auxdrone/wiki/5-Other) ([gdrive](https://drive.google.com/drive/folders/1gyG6wro13TIKs88v4bslll_FmlghzKFD)).  (Git/Github, etc).
  - Git
  - AWS certification
-->
  


<!-- 
- [1 APIs / API docs](1-APIs-and-API-docs) ([gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)). 
  - APIs: Django, Flask, FastAPI, Netlify, Nextjs, Nestjs, Nodejs. 
  - API docs: Swagger, Sphinx, Swashbuckle.  
  - Deployments (not AWS): Gitbook, Railway, Scalar, Pythonanywhere, Docker, NGROK.
- [2 AWS](2-AWS) ([gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)). 
  - API/doc deployments: ec2, Lightsail, S3, Amplify, EBS, ECS, Fargate, AppRunner, Lambda.
  - Other AWS (including CodeCatalyst, certification)
- [3 Code](3-Code) ([gdrive](https://drive.google.com/drive/folders/1gyG6wro13TIKs88v4bslll_FmlghzKFD)). 
  - Git, Swagger, Python, JavaScript, Typescript, CI/CD. 

-->
<!-- - [API sandbox docx (overview/planning)](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm) (v01 24.1128):
  - Currently lists all docx files (~125). 
  - Will gradually morph into an overview (especially of current and past deployments; its a bit expensive to keep more than a few deployments running on AWS) and planning doc.
  - Long term goal is to create complex full examples based on these (some rather simple) hands-on examples.  

- This [wiki](https://github.com/terrytaylorbonn/auxdrone/wiki/Home) 
- 
-->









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

<!-- Recent examples (full list at [Deployment history](https://github.com/terrytaylorbonn/auxdrone/wiki/Deployment-history)):
- 24.1207 [safe-plateau-00795-90ec3e27e4a0.herokuapp.com/db/](https://safe-plateau-00795-90ec3e27e4a0.herokuapp.com/db/) (Django on Heroku, following Heroku's GS) (docx [#131c](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO))
- 24.1126: [terra.ziptieai.net (http)](http://terra.ziptieai.net/) (Django, Docker, ECS, EC2, using Terraform; will add SSL soon) (docx [#235](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)) -->

<!-- 
  - [Examples](https://github.com/terrytaylorbonn/auxdrone/wiki/API-and-API%E2%80%90doc-examples)
Recent deployment [examples](https://github.com/terrytaylorbonn/auxdrone/wiki/Deployment-history#render) include
  - MERN stack with GraphQL (24.1230)
  - MERN stack on Render (24.1229)


- [Concepts](https://github.com/terrytaylorbonn/auxdrone/wiki/API-sandbox-concepts)
  - [APIs](https://github.com/terrytaylorbonn/auxdrone/wiki/API-concepts)
  - [Rabbit holes](https://github.com/terrytaylorbonn/auxdrone/wiki/Rabbit-holes)


- [Goals](https://github.com/terrytaylorbonn/auxdrone/wiki/Why-a-sandbox)
  - [Examples](https://github.com/terrytaylorbonn/auxdrone/wiki/API-and-API%E2%80%90doc-examples)
- [Deployments](https://github.com/terrytaylorbonn/auxdrone/wiki/Deployment-history) (public URLs)
- [Concepts](https://github.com/terrytaylorbonn/auxdrone/wiki/API-sandbox-concepts)
  - [APIs](https://github.com/terrytaylorbonn/auxdrone/wiki/Goals--and--concepts)
  - [Rabbit holes](https://github.com/terrytaylorbonn/auxdrone/wiki/The-Astro-rabbit-hole)
  - ["AI"](https://github.com/terrytaylorbonn/auxdrone/wiki/AI) (Copilot/ChatGPT)



- [Deployment history](https://github.com/terrytaylorbonn/auxdrone/wiki/Deployment-history) (public URLs of running deployments)
- [Why a sandbox?](https://github.com/terrytaylorbonn/auxdrone/wiki/Why-a-sandbox) (short, mid, and long term goals)
  - [Avoiding rabbit holes](https://github.com/terrytaylorbonn/auxdrone/wiki/The-Astro-rabbit-hole) 24.1222
- [Goals / Concepts](Goals--and--concepts) 
  - [API/API-doc examples](https://github.com/terrytaylorbonn/auxdrone/wiki/API-and-API%E2%80%90doc-examples)
- ["AI"](https://github.com/terrytaylorbonn/auxdrone/wiki/AI) (Copilot/ChatGPT)



- [Why a sandbox?](https://github.com/terrytaylorbonn/auxdrone/wiki/Why-a-sandbox) (short, mid, and long term goals)
- [Deployment history](https://github.com/terrytaylorbonn/auxdrone/wiki/Deployment-history) (public URLs)
- [API/API-doc examples](API-and-API‐doc-examples) 
- [Workflows](https://github.com/terrytaylorbonn/auxdrone/wiki/Workflows)
- ["AI"](https://github.com/terrytaylorbonn/auxdrone/wiki/AI) (Copilot/ChatGPT)
- [Github repos](https://github.com/terrytaylorbonn)  
- [Gdrive docs](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)
(described in the [\_API_deployment_history_.docx (WIP)](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm) doc) -->


