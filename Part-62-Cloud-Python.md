24.1030 [(gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) 

# 62.2a AWS hosted Web + API_docs (swagger)

*([63.5 Doc only deploy](63.5-API-doc-deploy) focuses on nodejs, sphinx, local host only stuff.. this page is about hosted)*

This page lists the AWS hosted Web + API_docs
- demos i have done (or almost got done). 
- each docx (with steps/notes) for each demo in [gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) (look for doc#, such as #213).
- currently xxxxx~22 OK (working) total

MOVE THIS TO 63.6?
- 62.1_(OK)_#229_gitbook_no-aws_swagger_GITBOOK_v01_24.1020.docx
  - try to put on ziptieai.net (route53) ??


<br>

## 2024.1020 new files (need to sort later) 
Past several days some challenging examples (and several failures)... not have time to organize them on this page... will do later... only 5/9 were OK...

<br>

## 1 Lightsail

- #227b node swagger
  - **62.1_(OK)_#227_aws_lightsail_GPT_v02_24.1020.docx**
- #231 node (todo)
- #232 node react (todo)

<br>

## 2 S3 (see pdf project1)

- #213 Felix cloudfront
- pdf project 1 (todo)

<br>

## 3 Amplify

- #211 fail

<br>

## 4 EBS

- xxx

<br>

## 5 EC2

- #224 fastapi
  - 62.1_(OK)_#224_aws_fastapi_ec2_PIXEGAMI_v01_24.1018.docx
- #221 flask
  - 62.1_(OK-TODO)_#221_aws_ec2_flask_VINCENT_v01_24.1017.docx
- #225 node swagger 
  - 62.1_(OK)_#225_aws_ec2_swagger_nodejs_GPT_v01_24.1019.docx

<br>

## 6 ECS

- xxx

<br>

## 7 Fargate

- #219

<br>

## 8 AppRunner

- #226 node swagger (FAIL)
  - 62.1_(FAIL)_#226_aws_apprunner_swagger_nodejs_GPT_v01_24.1019.docx
- #217 (TODO)

<br>

## 9 SAM (?)

<br>

## 10 OTHER

- 62.1_(FAIL-HACK)_#223_aws_fastapi_lambda_PIXEGAMI_v01_24.1018.docx
- 62.1_(FAIL)_#222_aws_fastapi_cloudrun_ST_v01_24.1018.docx
- 62.1_(STUCK)_#220_react_app_with swagger_GOOGLE-AI_v01_24.1017.docx



-------------

## 8 websites


- **62.1_(OK)_#227_aws_lightsail_GPT_v02_24.1020.docx** (mainly GPT and product docs as guide). Setup ziptieai.org (registered on Squarespace) on AWS LightSail with Wordpress.  <br> ![ziptieai_thumbnail2](https://github.com/user-attachments/assets/6a7009b9-3e5c-4060-90da-c490d3b8da18)
- (OK) **62.1_(OK)_#213_aws_host_website_custom_domain_https_21m_FELIX_v02_24.1010.docx** Host a Website on AWS with a Custom Domain and HTTPS | S3, Route 53, CloudFront, Certificate Manager [Felix Yu](https://www.youtube.com/@FelixYu) https://www.youtube.com/watch?v=kvlSep7m7Uk&list=PLVLP4csKTwDbhEybIwYk_4pmygVYTA8po&index=1 <br> ![image](https://github.com/user-attachments/assets/4e54686a-bbbf-4223-aa6f-c11e9be3f985)  This is setup for route53... strange errors, seemed like something with aws wrong. his vidoe 4 years old, so dialogs a lot different, but mine finally worked. i reorg'd, added my own good diagrams. aws gets chaotic with the endless dialogs.



<br>

## 5 API, swagger

- (23.03) **62.1_(OK)_#112_aws_api_gw_rest_LtoL_v01_24.1003.docx** AWS API Gateway | REST API for CRUD operations [ListenToLearn](https://www.youtube.com/@listentolearn2363) https://www.youtube.com/watch?v=mQov1eetSec // OVERVIEW PLAYLIST AWS  https://www.youtube.com/watch?v=QjB5h--LuG8&list=PLLuj64lk0VU7v9TTWPLQ2EePdOQCJSL_D <br> ![image](https://github.com/user-attachments/assets/9ba0ec17-891f-4bff-8ac2-fcbb2a4d1ec2)  
- **62.1_(OK)_#110_aws_api_gw_auth_api_keys_FELIX_v01_24.1003.docx (GREAT SHORT DEMO)** <br> (21.03) API Authentication via API Keys | AWS API Gateway [Felix Yu](https://www.youtube.com/@FelixYu) https://www.youtube.com/watch?v=V-ac_ZvdAW4 <br> ![image](https://github.com/user-attachments/assets/4e54686a-bbbf-4223-aa6f-c11e9be3f985)
- **62.1_(OK)_#109_aws_crud_serverless_api_FELIX_v01_24.1001.docx (EXCELLENT DEMO)** <br> [Python] Build a CRUD Serverless API with AWS Lambda, API Gateway and a DynamoDB from Scratch [Felix Yu](https://www.youtube.com/@FelixYu) https://www.youtube.com/watch?v=9eHh946qTIk&list=PLVLP4csKTwDYuaPo83MABH-VQY9xp1Gc4&index=4 <br> ![image](https://github.com/user-attachments/assets/4e54686a-bbbf-4223-aa6f-c11e9be3f985)
- (20.10) **62.X_(OK)_#205_node_swagger_expressjs_FOSTER_v01_24.1005.docx** Automatic Swagger Documentation with Node & Express [Kris Foster](https://www.youtube.com/@KrisFoster1) https://www.youtube.com/watch?v=eiSem0cqaN0 <br> ![image](https://github.com/user-attachments/assets/440f3a7e-208c-4850-93b5-bd2f166f32b7)
- (OK) **(COMPLETED 7/9 videos, video 9 implemented SWAGGER, start to finish)** NodeJS Express API Project [JacobToftgaard](https://www.youtube.com/@JacobToftgaard) https://www.youtube.com/playlist?list=PLhzvYd8WG2OaLDeCmK1b87gowK7ZYxAgr <br>  ![image](https://github.com/user-attachments/assets/f2ca2b38-6cb4-43c5-9a1b-62a5fb77e7d4) Typescript site I built start to finish that included swagger built in.. everything worked, only required 2 days!


<br>

## 6 SAM

- (21.06) **62.1_(OK)_#214_aws_sam_hello_world_7m_DCT_v02_24.1011.docx** Create Simple Hello-World with AWS Serverless Application Model (SAM) [Digital Cloud Training](https://www.youtube.com/@DigitalCloudTraining) https://www.youtube.com/watch?v=5HvEeAtmiHI <br> ![image](https://github.com/user-attachments/assets/f5cd228a-6011-4f5b-a9f0-b46b4411e03b)



<br>


<!-- =========================================================================================
<br>

## 62.1 CI/CD (AWS/GIT) 
SWAGGER / FELIX HOST WEBSITES
JUNK
## 62.2 AWS 

My goal is to 
- 1 Do hands-on tutorials and document
- 2 Create my own material, my own mini-projects (organized into a logical conceptual whole)
- 3 Create my own big picture coverage of major concepts

*But lately considering re-focusing on AWS Certified Developer - Associate (DVA-C01).*

This part 62 covers 
- 62.1 CI/CD (AWS/GIT) 
  - 62.1b GCP
  - 62.1c Azure
  - 62.1d Atlassian (also non-automation stuff / KISS)
- 62.2 AWS only (not CI/CD)
  - 62.2b GCP
  - 62.2c Azure
- 62.3 GIT ONLY
- 62.4 Python dev 

Part 63 covers Python.
-->


