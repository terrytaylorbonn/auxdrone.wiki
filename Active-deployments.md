
25.0130 The 3-digit numbers on this page refer to docx's on the [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

<!-- 
- https://nine01-devtamin.onrender.com
- https://nine01-devtamin.onrender.com/api/products
- FRONT2 (FULL) https://nine01-2b-react-for-node-api.onrender.com/
- MONGO devtamin:<password>@cluster0.kgsq0z2.mongodb.net/Node-API -->


### NOTE: URLs below may take up to 1 minute to spin up the first time (free plans). If the URL does not work, try again a minute later.

<!-- 
*This is DRAFT. At first I did a lot of hands-on demos, just to explore. Now going back, (1) doing inventory, (2) adding API to BE, (3) using API in FE, (4) adding swagger, (5) deploying, (6) updating existing docx's and this page, etc etc .... will take a while.*  -->

<br>

These demos are currently quite basic *(see the [Test deployment list](Test-deployments) for a historical list of old test demos)*. My goal is to have some really good demos up and running by mid-2025.

- 1 [#290](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) Main demo deployment (WIP)
- 2 CURRENT (diagram)
- 3 CURRENT (tables with public URLs) 
- 0 ZiptieAI sites
- 2 Current deployments

<br>

## 1 [#290](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) Main demo deployment (WIP)

Diagram shows the different components/tech that are part of the main demo (based on the Neupane example #290). 
The goal is to step-by-step build all components  
- focusing on demo'ing all aspect of the API-docs/APIs and  
- using CPLT (Copilot) as much as possible,

![image](https://github.com/user-attachments/assets/941bf091-c72b-457b-9ecf-c7e8476dab34)

<br>

## 2 CURRENT (diagram) deployments

![image](https://github.com/user-attachments/assets/7efaa5bd-74de-4ae1-93fa-f51963978037)

<br>

## 3 CURRENT (tables with public URLs) 

The tables below list the
- **3.1 Swagger (GQL)**
- **3.2 APIs (REST/GQL)**
- 3.3 Backends and any "linked" DBs
- 3.4 DBs 
- 3.5 Frontends (and any "linked" (displayed in FE UI) backends)



### NOTE: URLs below may take up to 1 minute to spin up the first time (free plans). If the URL does not work, try again a minute later.

<br>

### 3.1 Swagger (GQL)

| Backend | Type | URL |
| ------------- | ---- | ------- | 
| [#290](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) | Swagger | two90-express-vite-neupane.onrender.com/api-docs | 290 |
| [#901](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) | swagger  | nine01-devtamin.onrender.com/api-docs |
| [#244](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) | swagger | LH:8080/products-api/v1/ui/#/Products/get_all_products  |
| [#238](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) | swagger | render-flask-deployment-qg5s.onrender.com/swagger  |


<br>



### 3.2 APIs (REST/GQL)

Most API are incomplete (limited endpoints). See the swagger for which endpoints are implemented.

| Backend | Type | URL |
| ------------- | ---- | ------- | 
| [#290](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) | REST | two90-express-vite-neupane.onrender.com/api/create |
| [#901](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) | REST | nine01-devtamin.onrender.com/api/products |
| [#240 FE](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) | REST | LH:8000/example/external-api |
| [#244](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) | REST | LH:8080/products-api/v1/products |
| [#238](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) | REST | POST render-flask-deployment-qg5s.onrender.com/add |



<br>


### 3.3 Backends

| Backend | Type | Deploy | Status | URL | Linked DB |
| ------------- | ------- | ------ | --- | --- | --- |
| [#290](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) | EN | Render | OK | two90-express-vite-neupane.onrender.com | techNotesDB |
| [#901](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) | EN | Render | OK | xxx | ?? |
| [#244](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) | Flask (gen'd by SwaggerHub from yaml) | Lhost? | ?? | xxxx | ?? |
| [#238](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) | Flask | Render | OK | render-flask-deployment-qg5s.onrender.com/?  | --- |
| [#261](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) | ENM | Render | OK | xxx | xxx |

<br>

### 3.4 DBs



| Type | DB | 
| ------- | ------ |
| Mongo | cluster0.kgsq0z2.mongodb.net/Node-API |
| Mongo | cluster0.elj3r.mongodb.net/techNotesDB |

<br>

### 3.5 Frontends

| Frontend   | Type    | Deploy | Status | URL                                      | Linked backend |
| --- | ---     | ---    | ---    | ---                                      | ---               |
| [#901a](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) | React | Render | OK     | nine01-devtamin.onrender.com     | 901               |
| [#901b](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) | React | Render | OK     | nine01-2b-react-for-node-api.onrender.com     | 901               |
| [#240](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) | Django (gen'd from Vercelemplate) | Lhost? | ??     | ??     | 244               |
| [#267](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) button "Swagger" in footer | React   | Render | OK     | two67-tailwind.onrender.com      | 238 /swagger (25.0122)   |
| [#261](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) | React   | Render | OK     | technotes-msxi.onrender.com      | 261               |


<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>






--------
-----------
-----------
-------------

<br><br><br><br><br><br><br><br><br><br><br><br><br>

25.0130 (0112) [(Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)




This page lists the public URLs of the ZiptieAI and tech demo deployments (WIP). 
- 0 ZiptieAI sites
- 2 Current deployments



NOTE: 
- Some links require 1+ mins to spin up on the first request (free hosting plan limitations).
- See the [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) docx's (#123 etc) for deployment details (these are my detailed internal docs). 

<br><br> 

# LATEST


- 25.0130 #293 https://two93-just-the-docs-template.onrender.com/ 

<br><br> 

# 0 ZiptieAI sites
- ziptieai.com
  - **25.0112 Prototype Vue/Tailwind site for API sandbox** @ [apisandbox3.ziptieai.com](https://apisandbox3.ziptieai.com/) (forwards to https://two85-hoobank2.onrender.com/). See [#285_(OK)\_react_tailwind_render_JSMASTERY_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) for setup. I'd like this to eventually look like https://konghq.com. <br> ![image](https://github.com/user-attachments/assets/d1e7850d-0e75-4e60-9a56-78e9716584f1)
  - apisandbox.ziptieai.com (sites.google.com simple test)
  - scalar.ziptieai.com/reference (swagger tests)
  - docs.ziptieai.com/en/latest (RTD/Sphinx test) 
  - gitbook.ziptieai.com/webinar-test-site/basics/openapi (test)
- DOWN
  - ziptieai.net (AWS; shut down everthing to save costs)
  - ziptieai.org
 

<br><br> 



# 2 Current deployments

<br> 

## Render 

#### [#267](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) 25.0102 Tailwind CSS https://two67-tailwind.onrender.com <br>
  - Based on a 3-hour video from Dave Gray.<br>
  ![image](https://github.com/user-attachments/assets/451f32b8-065d-4524-b83d-ab28771a586c) ![image](https://github.com/user-attachments/assets/8b63545a-d8f4-4a34-9c74-b4fb0bb9b9b3)
#### [#261](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) MERN (Mongo, Express, React, Node)  https://technotes-msxi.onrender.com. 
  - Based on an 8 hour video tutorial (required a week to get running).<br>
  ![image](https://github.com/user-attachments/assets/9c35669b-eaf4-4f60-8679-84070d68a536) ![image](https://github.com/user-attachments/assets/d4d24f49-a153-4d03-b4cb-4850ad51b004)
#### [#238](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) Flask 24.1209 https://render-flask-deployment-qg5s.onrender.com.

<br>

## AWS
**All turned off or deleted to save costs (see "3 Previous deployments" near end of this page).**

<br>

## Github (drone sites)  
ZiptieAI was originally created as the documentation site for the AI drones I built in 2024 (not part of the API sandbox, but listed here in any case). In the future I might want to focus on website deployments (so I list these drone examples here).
- **(ON) [ziptieai.com](https://ziptieai.com/)** *(AI drones main site; Jekyll, outdated; github ttbiz2)* <!-- (Squarespace) -->
- **(ON) [docs.ziptieai.com](https://docs.ziptieai.com/)**  *(AI drones docs; ReadTheDocs (Sphinx); github ttbonn)*
- (ON) [ziptieai.com/01tut](https://ziptieai.com/01tut/) React demo deploy (simple) #258_(OK-MOSTLY)_react_GRAY_v02_24.1221.docx. Its actually a good Copilot example :) .


<br>

## NETLIFY
- (ON) https://glistening-beijinho-65bd06.netlify.app #260_(OK-HALF)_astro_blog_INPUBLIC_v02_24.1222.docx About half of it works (a real rats nest of programming). 
- (ON) (BASIC TEMPLATE ONLY) hugo NETLIFY #248_(OK)_hugo_GPT_v01_24.1213.docx** https://hey-there-hugo2.netlify.app/ 
- (ON) #255_(OK-HALF)_astro_vercel_netlify_JQQUICK_v01_24.1218.docx https://unique-bombolone-fb0772.netlify.app/ 
- (ON) https://cosmic-bienenstitch-249a8c.netlify.app/  React demo deploy (simple) #258_(OK-MOSTLY)_react_GRAY_v02_24.1221.docx. Its actually a good Copilot example :) . *Seems to be a problem with this.. I think I made a mistake by using the same repo for NETLIFY and GITHUB deployments... stuff added for GITHUB maybe caused an error.*


<br>

## VERCEL

- (ON) [#252](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) Angular boilerplace VERCEL 24.1214 https://angular-boilerplate-omega-two.vercel.app/. 
  - I usually startout by doing Youtube demos, but for this demo I did quite a lot based on input from Copilot (inline in VSCode) and (Chat) GPT. Both are amazingly accurate and helpful. 
- (ON) #255_(OK-HALF)_astro_vercel_netlify_JQQUICK_v01_24.1218.docx https://afraid-ablation.vercel.app/
- (ON) nextjs neon VERCEL #253_(OK)_nextjs_neon_vercel_TOM_v02_24.1217.docx https://comment-anon-3b99p3qq0-terry-taylors-projects.vercel.app/ 
- (ON) (BASIC TEMPLATE ONLY) docusaurus VERCEL #250_(OK)_docusaurus_GPT_v01_24.1214 https://docusaurus-eight-sage.vercel.app/
- (ON) (BASIC TEMPLATE ONLY) jekyll VERCEL #251_(OK)_jekyll_GPT_VERCEL_v01_24.1214.docx https://jekyll-tau-five.vercel.app/

<br>


## PythonAnywhere
- (ON) [ttaylor502.pythonanywhere.com](https://ttaylor502.pythonanywhere.com/) [(#131 OK)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) 24.1122 v01 very basic app; <br> [swagger added 24.1123](https://ttaylor502.pythonanywhere.com/api/v1/swagger/schema/) (the manually added ping endpoint works)

<br>

## CloudFlare
- #246_(OK)_hono_starter_kit_RASMIC_v01_24.1212 https://hono-server.terrytaylorbonn.workers.dev/


<br>

## Scalar
- (ON) [scalar.ziptieai.com/reference](https://scalar.ziptieai.com/reference) *([#121](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)??) (Scalar.com swagger)*

<br>

## Gitbook
- (ON) [gitbook.ziptieai.com](https://gitbook.ziptieai.com/webinar-test-site/group-1/page-2) *([#229](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)) ($79/month for custom URL)* 

<br>

## Railway
- (ON) [railyway / swagger](https://swaggerrailway-production.up.railway.app/api-docs/) *([#49](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO))*

<br>

<!-- 2_#221_(OK-TODO)_(62.1)_aws_ec2_flask_VINCENT_v01_24.1017.docx (22.05) Creating a Flask Web Server in EC2 -->

<br>
<!-- ======================================================================================== -->
