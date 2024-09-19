*24.0919 (page created 24.0908). All working docs are available on the [Gdrive](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1). This page (a WIP work in progress) will probably be split up into separate pages (for Python, C#, GraphQL, etc) in the future.* 


### **This part of the ZiptieAI drone wiki focuses on APIs** 
**CTRL-F search for "(OK)" for working demos.** The objective of this part is to describe and demo the Python/C# API ecosystem in a complete and very conceptually organized way (something I have not found anywhere in the internet / Youtube). I originally planned to discuss only basic aspects that are enough for most drone apps, but now this page (WIP) contains the following:
- Links to demos of my previous work and hands-on demos of latest tools.
- Description of API concepts (my own birds-eye view).
- Links to documents (on [Gdrive](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)) that describe step-by-step how to setup hands-on demos.
- FUTURE: Do more advanced (and better quality) tutorials/demos behind the paywalls (Coursera, etc).
- END GOAL: Make my own versions of demos (detailed start-to-finish), focusing on simple examples that demo key functionality (this is what I have done throughout the ZiptieAI wiki). *I can't post most of the contract work I have done, so these demos will be ersatz examples of my work.*


<br>



# Contents
- Demos (my previous work and hands-on examples)
- Concepts
- Hands-on examples for various toolsets ([Gdrive](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1) docs):
  - 0 Config server (no API)
  - 1 Create API (may have docs)
  - 2 Create API docs (if not created with API (1))
  - 3 Test (Postman)
  - 4 Publish API docs (to web)
  - 5 Deploy API server
  - 6 SDKs (future)
- Notes

<br>




# Demos

### Previous work

The following are docs I created recently for an API doc project. I can only post limited info online (I can go into detail in a video interview).
  - [5000 line Swagger file](5000-line-Swagger-file). I was not allowed to edit the code base, so I create (from scratch) this Swagger file based on a very large Postman collection of API tests.
  - [Complete doc set](Complete-doc-set). Docs I created.
  - [Project doc plan _readmefirst_terry_docs_23.0901_24.0917.docx](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1). Explains in detail the complete set of documents I created.

### Hands-on examples (WIP)

Most of the projects I've worked on recently are confidential (not public and confidential). So I am (WIP) putting together basically a set of hands-on examples for the following:

- FASTAPI
  - Config backend with default API
  - Customize API Swagger
  - Deploy
- FLASK
  - Config backend
  - Add swagger
  - Deploy
- Django
  - same (do later)
- C#
  - Config backend
  - Swashbuckle, NSwag

##### Comparisons of the Python platforms
- ***I built the same app 3 times | Which Python Framework is best? Django vs Flask vs FastAPI [Patrick Loeber](https://www.youtube.com/@patloeber) https://www.youtube.com/watch?v=3vfum74ggHE
- FastAPI, Flask or Django - Which Should You Use? [Tech With Tim](https://www.youtube.com/@TechWithTim)  https://www.youtube.com/watch?v=cNlJCQHSmbE
- FastAPI vs. **Django REST Framework**: Which One Should You Choose? [Eric Roby](https://www.youtube.com/@codingwithroby) https://www.youtube.com/watch?v=bGw9An9rI18




<!--
Eventually this will contain links to hands-on example demos.
- [Simple Gitbook demo](https://terrytaylorbonn.gitbook.io/demo-api-documentation/) ([config](https://app.gitbook.com/o/OV5YPijgd9nlQoigCn3M/sites/site_ktJdI))
- [docs.ziptie.com](https://docs.ziptieai.com/en/latest/). Will add some demos in the near future to this site.
-->

<br>




# Concepts

See also ___concepts.docx on [Gdrive](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1).


### Pie in the sky workflows 
- Swagger: Design APIs first (no one does this).


### Ideal workflows 
- Create (basic) APIs.  
- Create API definitions / schemas from code. 
- Publish API docs (hosting sites, Railway, AWS, Gitbook, Heroku, etc).



### Real-world API doc workflows 

The following is the typical workflow for my recent projects:
1. Collect the existing erratic incorrect API docs (what little existed).
1. Learn the API hands on (using Postman/Swagger) with minimal assistance.
1. Make my work available internally (usually via simple tool like Github wiki).
1. Create hands-on quick start / getting started docs (with examples, examples, examples). 
1. Create conceptual explanation of the big picture.
1. Create sanitized/obfuscated version of API (generate from code or (my preference) edit swagger file directly).
1. Publish the API (first internally, then externally) in something like Gitbook, some React app, etc.

The API docs I created provided details about the options, workflows, and prerequisites for endpoints. Documenting special cases that often are difficult to specify with just a swagger file. 

All projects were successful. However
- Published output was only made available to customers (not public) or the product failed.
- My working docs were the confidential property of the client.  
- I did not record the details of what I did. That last day on the project always came much quicker than I expected.





<br>

# 0 Configure server (no API)

- 63.0_#28_1.1_DJANGO_DaveGray_v03_24.0814_0916.docx  https://www.youtube.com/watch?v=Rp5vd34d-z4 
  - for #1 create api try (google "add swagger to django rest framework")
    - https://django-rest-swagger.readthedocs.io/en/latest/
    - https://www.django-rest-framework.org/topics/documenting-your-api/
    - https://www.geeksforgeeks.org/swagger-integration-with-python-django/
    - Swagger API documentation with Django REST Framework  [Developer Timeline](https://www.youtube.com/@developertimeline) https://www.youtube.com/watch?v=fbIFdWj8PsY
- FLASK WEBSITE deployment page has good server info
  - https://flask.palletsprojects.com/en/3.0.x/quickstart/
  - https://flask.palletsprojects.com/en/3.0.x/tutorial/
  - **https://flask.palletsprojects.com/en/3.0.x/deploying/

<br>


# 1 Create API (may have docs)

## #1a REST

### No swagger

#### Worked

*The following demos worked... details in .docx.*

FLASK
- **(OK)** *63.3a_#21_(3.0)_flask_rest_api_tutorial_DaveGray_v02_24.0811_0903_0916.docx
- **(OK)** 63.1_#24_Python_REST_API_Tutorial-Building_a_Flask_REST_API_Tech_With_Tim_v01_24.0915.docx // youtube.com/watch?v=GMppyAPbLYk
  - 20.07, 70mins, sqlalchemy db, copilot guessed much of it
- **(OK)** 63.1_#4_Create_A_Python_API_in_12_Minutes_Tech_With_Tim_v01_24.0915.docx

#### Failed

*My goal is to do a quick sampling of what's out there... if I run into a problem, I dont want to spend a lot time debugging. So just drop it.*
- XXX (ERROR) 63.1_#25_Python_FAST_API_Tutorial_Tech_With_Tim_v01_24.0915.docx [Tech With Tim](https://www.youtube.com/@TechWithTim) https://www.youtube.com/watch?v=-ykeT6kk4bk
  - pic blocking code, he never says a thing :)
- XXX (NEGATIVE READER COMMENTS.. NOTHING FROM TIM.. MAYBE TRY LATER) 63.1_#26_Quickly_Authenticate_Users_with_FastAPI_and_Token_Authentication_akamai_Tech_With_Tim_v01_24.0915.docx  (GIT, 24mins, techwithtim) **Quickly Authenticate Users with FastAPI and Token Authentication** [Akamai Developer] 
 (https://www.youtube.com/@AkamaiDeveloper) https://www.youtube.com/watch?v=5GxQ1rLTwaU&t=694s0



### With Swagger

#### Worked

*The following demos worked... details in .docx.*

FASTAPI
- **(OK)** 63.1a_#30_FastAPI_Introduction_Build_Your_First_Web_App_Python_Tutorial_01_24.0918.docx   FastAPI Introduction - Build Your First Web App - Python Tutorial [Patrick Loeber](https://www.youtube.com/@patloeber) https://www.youtube.com/watch?v=0RS9W8MtZe4
- **(OK)** 63.1_#27_Python_FastAPI_Tutorial_Build_a_REST_API_in_15_Minutes_v01_24.0916.docx
  - Python FastAPI Tutorial: Build a REST API in 15 Minutes [pixegami](https://www.youtube.com/@pixegami) https://www.youtube.com/watch?v=iWS9ogMPOI0

FLASK
- **(OK)** (24.01,50mins) (PAYWALL... but good overview) 63.1_#29_Build_APIs_with_Flask_the_right_way_02_24.0918.docx Build APIs with Flask (the right way) [microapis](https://www.youtube.com/@microapis) https://www.youtube.com/watch?v=mt-0F_5KvQw (NOTE: PUT at the end of demo returned 500.. otherwise all OK)


### TODO 

WED

- 20.09 GIT Intro to FastAPI - The Best Way to Create APIs in Python? [Pretty Printed](https://www.youtube.com/@prettyprinted) https://www.youtube.com/watch?v=kCggyi_7pHg
- 21.01 GIT FastAPI Authentication Example With OAuth2, JSON Web Tokens and Tortoise ORM [Pretty Printed](https://www.youtube.com/@prettyprinted)  https://www.youtube.com/watch?v=6hTRw_HK3Ts
- search "stepzen"
- #2a.1,2 swash, nswag... MOVE -->> #1 ?
  - #6 nswag logan, 
  - #12 swash, nswag
- #2a.5 sphinx.. this is just publishing? 
  - if so move -->> #3a
- Build your first REST API with Flask and PostgreSQL [teclado](https://www.youtube.com/@tecladocode) https://www.youtube.com/watch?v=DlNIXC9SaF4
- 20.08 GIT FastAPI AWS Lambda Deployment with GitHub Actions Pipeline [Very Academy](https://www.youtube.com/@veryacademy) https://www.youtube.com/watch?v=UauMQGqaxGo
- ***(23.08,21mins,paywall) Why You NEED To Learn FastAPI | Hands On Project [Travis Media](https://www.youtube.com/@TravisMedia) https://www.youtube.com/watch?v=cbASjoZZGIw // 2 more videos behind paywall.. db, react, .. should be worth it



----------

- 21.08 SWAG GIT Build and Deploy a Complete REST API with Python Flask Tutorial. [Cryce Truly](https://www.youtube.com/@crycetruly) https://www.youtube.com/watch?v=WFzRy8KVcrM
- ** (email for code) 20.11 WebAPI Improvements in .NET 5 - OpenAPI, Better F5, and NSwag [IAmTimCorey](https://www.youtube.com/@IAmTimCorey) https://www.youtube.com/watch?v=nY-w9wPFEuY
- https://www.dreamfactory.com/features
- REST API Crash Course - Introduction + Full Python API Tutorial [Caleb Curry](https://www.youtube.com/@codebreakthrough)   https://www.youtube.com/watch?v=qbLc5a9jdXo
- 63.1a #1 [3] Tim Corey (NSwag, OpenAPI, Net 63.1_api_swagger-gen_web-publish_v04_24.0908.docx
- 63.1a #2 [5] geeks flask  63.1_api_swagger-gen_web-publish_v04_24.0908.docx
- 63.1a #3 [6] How To Create a Python API With FastAPI - Full Tutorial Tech With Tim  63.1_api_swagger-gen_web-publish_v04_24.0908.docx
- 63.1a #5 [7] SAFRS  2018 Pollett SPOTLIGHT   63.1_api_swagger-gen_web-publish_v04_24.0908.docx
- 63.1a #7 (ERROR) Quick way to build rest api in python (Swagger  OpenAPI) Daniel Persson   63.1_api_swagger-gen_web-publish_v04_24.0908.docx
- 63.1a #9 [1] FastAPI Beyond CRUD Full Course - A FastAPI Course  Ssali (long winded) 24.0909   63.1a-1_api_create_v04_24.0913.docx
- (GIT, 20mins, good) How to Use FastAPI: A Detailed Python Tutorial ([ArjanCodes](https://www.youtube.com/@ArjanCodes)) https://www.youtube.com/watch?v=SORiTsvnU28 
- (GIT, 4hrs, good audio) FastAPI - A python framework ([Bitfumes - AI & LLMs](https://www.youtube.com/@Bitfumes)) https://www.youtube.com/watch?v=7t2alSnE2-I 
- (GIT, 3.5 hrs, terrible english) FastAPI - JWT Auth - (Register, Account Verification, Login, Refresh Token, Forgot Password etc) ([Describly](https://www.youtube.com/@Describly)) https://www.youtube.com/watch?v=7_3TnuQ4EVY 
- (subscribe? 51 mins, music, 23.06) How to build a React + FastAPI application (Full Stack Guide) [Eric Roby](https://www.youtube.com/@codingwithroby) https://www.youtube.com/watch?v=0zb2kohYZIM  In this step-by-step tutorial on building a full-stack web application. We'll be using React for the frontend, FastAPI for the backend, and SQLite as our database, supported by SQLAlchemy and Pydantic

## #1b GraphQL

### TODO

- *(GIT, 3.5hrs) **Build and Deploy a GraphQL API using NodeJS (tutorial for beginners)** [notJust․dev](https://www.youtube.com/@notjustdev)  https://www.youtube.com/watch?v=UYQSVH6B1k4

### Other
- ($2, no Gpay) GraphQL Crash Course https://netninja.dev/p/graphql-crash-course
- 63.1b #13 [4] graphql examples (potpourri)   63.2_(1.4)_api_sdk_graphql_v06_23.0901_24.0903_SANITIZED.docx
- 63.1b #19  httpswww.digitalocean.comcommunitytutorialsq=apollo   63.2_(1.4)_api_sdk_graphql_v06_23.0901_24.0903_SANITIZED.docx
- 63.1b #20 hasura.iolearngraphqlintro-graphqlgraphql-mutations    63.2_(1.4)_api_sdk_graphql_v06_23.0901_24.0903_SANITIZED.docx
- *(NetNinja, 90mins) **GraphQL Course for Beginners** [freeCodeCamp.org](https://www.youtube.com/@freecodecamp)  https://www.youtube.com/watch?v=5199E50O7SI


<br>

# 2 Create API docs (if not created with API (1))

Examples that add swagger creation to existing code. 

FLASK TODO:
- ****(23.05,GIT) How to Easily Create REST APIs with Flask-RESTX [Pretty Printed](https://www.youtube.com/@prettyprinted) https://www.youtube.com/watch?v=Qf0wri9MvMY
- **Add Swagger to Flask API project with OpenAPI [Vincent Stevenson](https://www.youtube.com/@VincentStevenson) https://www.youtube.com/watch?v=ayn-I9sV7BU

FASTAPI:
- https://fastapi.tiangolo.com/how-to/extending-openapi/#the-normal-process



## #2a REST (swagger) 


- **(5ya, GIT) Add Swagger UI to Python Flask API [SBCODE](https://www.youtube.com/@sbcode) https://www.youtube.com/watch?v=iZ2Tah3IxQc
- 63.2a #23 rlabbe fork 24.0831 (THIS IS FOR CREATING ADD SWAGGER ETC)   63.9_(20b_1)_api_rlabbe_fork_(+swag+flask)_v02_24.0903.docx


### #2a.1 Swashbuckele

- 63.2a.1 #12  [1] microsoft (.NET + APIs + SwashbuckleNSwag)   63.2_(1.4)_api_sdk_graphql_v06_23.0901_24.0903_SANITIZED.docx


### #2a.2 Nswag

- 63.2a.2 #12  [1] microsoft (.NET + APIs + SwashbuckleNSwag)   63.2_(1.4)_api_sdk_graphql_v06_23.0901_24.0903_SANITIZED.docx
- 63.2a.2 #6 3 How to Generate C# Http Client in NSwag Swagger codegen Swashbuckle  Logan Dunning   63.1_api_swagger-gen_web-publish_v04_24.0908.docx
- 63.2a.2 #17 How To Use Nswag With ASP.NET Core And Generate Client Code With Nswag Studio   
- 63.2_(1.4)_api_sdk_graphql_v06_23.0901_24.0903_SANITIZED.docx

### #2a.7 Manually create 

- Swagger editor
- VSCode
- (20.11) NO GIT (manual create with swagger) OpenAPI 3.0 Tutorial| Swagger Tutorial For Beginners | Design REST API Using Swagger Editor  [Tutorials Pedia](https://www.youtube.com/@TutorialsPediaVideos)  https://www.youtube.com/watch?v=mViFmjcDOoA



## #2b Sphinx (not Swagger)

WORKS

- (OK) (WSL) 63.2b_#31_zero2hero_sphinx_WSL_01_24.0919.docx zero 2 hero sphinx https://www.youtube.com/playlist?list=PLMQPLA3qF-uuD2p6s7qEjhIawm8pIqYr-


TODO 
- SPHINX READTHEDOCS (I tried on win11… need to try wsl2) https://sphinx-tutorial.readthedocs.io/start/ 
- ***(GIT) Automate Python Documentation | Use Sphinx + GitHub actions to publish documentation  [Python 360](https://www.youtube.com/@python360)  https://www.youtube.com/watch?v=bjUkCCn2VoU
  - https://github.com/RGGH/jubilant-lamp
  - https://redandgreen.co.uk/sphinx-to-github-pages-via-github-actions/  
- (GIT) Sphinx - How to generate documentation from python doc strings - Five + Minutes on Tips and Tricks  [Learn Programming with Joel](https://www.youtube.com/@learnprogrammingwithjoel5654)  https://www.youtube.com/watch?v=BWIrhgCAae0 
- ($25) Introduction to Sphinx Python Document Generation [Real Python](https://www.youtube.com/@realpython) https://www.youtube.com/watch?v=nZttMg_n_s0 Documenting Python Projects With Sphinx and Read the Docs (Overview) https://realpython.com/lessons/python-sphinx-overview/ 

<!--  - ![image](https://github.com/user-attachments/assets/f47b13b3-4ac8-4097-8b2b-d860219978d9)
  - ![image](https://github.com/user-attachments/assets/f2e16830-28f0-4192-92aa-e5416023d349)
  - ![image](https://github.com/user-attachments/assets/68730326-7eee-4d74-a9d5-c610bb8c4d1c) -->




## #2c graphQL (just use schema, or generate something?) 

(was 4b graphql (stepzen/anvil))

- (22.03) 63.3b_#14a_documenting_graphQL_api_stepzen.docx (https://www.youtube.com/@StepZen, IBM company)  https://www.youtube.com/watch?v=8Q31P9n0W2Y
  - Build & Deploy a GraphQL API With StepZen in Minutes [StepZen, an IBM Co](https://www.youtube.com/@StepZen)https://www.youtube.com/watch?v=CHJ9he5KlNs
  - https://stepzen.com/developers
  - **QUICKSTART https://stepzen.com/docs (readthedocs?)
- 63.3b #14b [5] documenting graphQL api spectraQL (ANVIL, https://github.com/anvilco/spectaql)  DOCUMENT (NO YOUTUBE) https://www.useanvil.com/blog/engineering/autogenerate-graphql-docs-with-spectaql/

### OTHERS 
- *docs.github.com/en/graphql/reference/queries
- nordicapis.com/how-to-autogenerate-graphql-api-documentation/
  - 1. SpectaQL
  - 2. Magidoc
  - 3. DociQL
  - 4. Graphql-docs
  - 5. GraphDoc
  - Learn The GraphQL Schema
- GraphQL schema itself can include a lot of documentation. You can add descriptions to every field
- github.com/magidoc-org/magidoc
- github.com/anvilco/spectaql
- developer.ibm.com/articles/awb-creating-static-documentation-graphql-apis-using-graphql/
  - https://register.saas.ibm.com/apic/trial/aws?cm_sp=ibmdev-_-developer-_-trial

<br>







<br>

# 3 Test (Postman) 


![image](https://github.com/user-attachments/assets/48468c02-64df-4c55-b056-1ec416d8bcdf)

- (Despa, 2019) Sending GraphQL Queries in Postman  [Valentin Despa](https://www.youtube.com/@vdespa) In this video, we take a first look at a totally new feature in Postman 7.2 which allows you to send a GraphQL query using Postman.  https://www.youtube.com/watch?v=GLdcIXjkb7k
- tRPC, gRPC, GraphQL or REST: when to use what? [Software Developer Diaries](https://www.youtube.com/@SoftwareDeveloperDiaries) https://www.youtube.com/watch?v=veAb1fSp1Lk

<br>





# 4 Publish API docs (to web)

(was 4a REST)

### main
- about.readthedocs.com (i used this for ziptieai.com.. almost forgot it :) ) 
- readme.com
- *tom_johson 2023 https://idratherbewriting.com/learnapidoc/publishingapis.html
- *Gitbook
- Gitwiki
- *theneo.io "stripe like api docs in seconds"
- sphynx
- **23.02 (GIT, themes) How To Create STUNNING Code Documentation With MkDocs Material Theme [James Willett](https://www.youtube.com/@james-willett) https://www.youtube.com/watch?v=Q-YA_dA8C20



### second
- Apigee edge. https://docs.apigee.com/api-platform/publish/portal/publish-apis, https://docs.apigee.com/
- apigee gcp   https://cloud.google.com/apigee/docs/api-platform/publish/portal/publish-apis#what-published
- oracle https://docs.oracle.com/en/cloud/paas/api-platform-cloud/index.html
- amazon https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-documenting-api-with-console.html
- *postman  https://learning.postman.com/docs/publishing-your-api/api-documentation-overview/
- *azure  https://learn.microsoft.com/en-us/azure/api-management/import-and-publish
- *mulesoft "Publish an API to a Public Portal" https://docs.mulesoft.com/exchange/to-share-api-asset-to-portal
- ?? rapid https://rapidapi.com/collection/list-of-free-apis
  - https://rapidapi.com/hub
  - https://www.geeksforgeeks.org/how-to-publish-any-api-on-rapid-api-platform/#

### dreamFactory
- g2  https://www.g2.com/products/dreamfactory/reviews   "Where you go for software"
- DreamFactory  https://blog.dreamfactory.com/5-best-api-documentation-tools
- DapperDox

### document360
- document360 https://document360.com/blog/api-documentation-tools/
- Stoplight   https://stoplight.io/api-documentation-guide
  - 2023 [API Documentation Best Practices – Full Course](https://www.youtube.com/watch?v=0CSyIBHQy9g)
- APItoolkit
- readme.com
- Redocly https://redocly.com/redoc

### other
- api dog https://apidog.com/help/api-versioning/publish-api-version
- mulesoft https://docs.mulesoft.com/exchange/to-share-api-asset-to-portal
- apimatic https://www.apimatic.io/product/publish
- akana ??? https://www.akana.com/
- kong  https://docs.konghq.com/konnect/dev-portal/publish-service/
- soapui (smartbear) https://www.soapui.org/
- stoplight 
- mulesoft

<br>



# 5 Deploy API server

- How to Deploy FastAPI on AWS EC2: Quick and Easy Steps! [pixegami](https://www.youtube.com/@pixegami) https://www.youtube.com/watch?v=SgSnz7kW-Ko
- Deploy FastAPI on AWS Lambda ⚡ Serverless hosting! [pixegami](https://www.youtube.com/@pixegami) https://www.youtube.com/watch?v=RGIM4JfsSk0

<br>



# 6 SDKs (future)

- 63.5 #15 Build a .NET SDK with OpenAPI and NSwag  .NET Conf 2022 (no git)   63.2_(1.4)_api_sdk_graphql_v06_23.0901_24.0903_SANITIZED.docx
- 63.5 #16 Writing a Python SDK (git) hedera smart contracts    63.2_(1.4)_api_sdk_graphql_v06_23.0901_24.0903_SANITIZED.docx
- 63.5 #22 rlabbe fork 24.0831 (THIS IS FOR CREATING OWN SDK OFF OF THIS)    63.9_(20b_1)_api_rlabbe_fork_(+swag+flask)_v02_24.0903.docx


<br>



# Notes 


- The Right Way To Build REST APIs [Awesome](https://www.youtube.com/@awesome-coding) https://www.youtube.com/watch?v=CVBpYfPKGlE
- (strange) Documentation of a Custom Python Package using Sphinx and Read the Docs | ubml | [‪@UBprogrammer‬](https://www.youtube.com/@UBprogrammer)
[UBprogrammer](https://www.youtube.com/@UBprogrammer) https://www.youtube.com/watch?v=oHH40yXI2A8 
- run api tests on R. Labbe python repo fork @ https://github.com/rlabbe/filterpy/tree/master. [20b_1_rlabbe_fork_api_v01_24.0831.docx](https://drive.google.com/drive/folders/1EOvy3oSQ8TnBcoyCdfij9VwrzEvoKKkN)
- for python / api + swagger + web
  - python 
    - demos 
      - xxhttps://www.geeksforgeeks.org/swagger-ui/#
      - https://www.geeksforgeeks.org/implement-a-python-rest-api-with-flask-flasgger/
      - https://swagger.io/blog/api-development/automatically-generating-swagger-specifications-wi/
    - FORK github.com/rlabbe/filterpy/tree/master docu
    - add stuff to create swagger
    - import swagger into
      - gitbook

### Web socket APIs ??

- mozilla  The WebSocket API (WebSockets)  https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API
- amazon   https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html
- tutorialspoint https://www.tutorialspoint.com/websockets/websockets_api.htm
- geeks https://www.geeksforgeeks.org/difference-between-rest-api-and-web-socket-api/#



### Apps of interest

My focus is on the the following 

- Python
  - fastapi
  - flask
  - django. add swagger: 
    - github.com/tfranzel/drf-spectacular
    - drf-yasg.readthedocs.io/en/stable/
    - appliku.com/post/django-rest-framework-swagger-openapi-tutorial/
- C# 
  - Swashbuckle
  - NSwag
- Java (Spring)
- Swagger editor, Postman
- Deployment
- GraphQL


<!-- =========================================================================

<br>

- 63.0 #18 TS digitalocean setting-up-a-node-project-with-typescript WORKS!   63.2_(1.4)_api_sdk_graphql_v06_23.0901_24.0903_SANITIZED.docx


Details
- ___#8 OVERVIEW.docx
- #0 Config server (no API)
- #1 Create (config server + API)
  - #1a REST
  - #1b GraphQL
  - #1c Websocket, RPC, etc ??
- #2 Generate contract docs (if not auto-gen'd in #1)
  - #2a REST (Swagger)
    - #2a.1 Swashbuckle
    - #2a.2 NSwag
    - #2a.5 Sphinx
    - #2a.7 Manually create
  - #2b graphql (just use schema, or generate something ?) 
- #3 Publish API docs (if not auto-pub'd in #1 or #2)
  - #3a Publish REST (to web)
  - #3b Publish graphql (doc gen) 
- #4 Testing
  - #4a Postman (http, graphql, gRPC, websocket, socket.io, mqtt)
- #5 Create (document) SDKs ??  
-->


<!-- 
# Contents
- **Demos**. Demos and some of my previous work.
- Concepts
- Hands-on examples for various toolsets:
  - #0 Config server (no API)
  - #1 Create API (this has not been a part of my previous API doc jobs, but its good to understand the basics).
  - **#2 Generate contract docs** (if not auto-gen'd in #1)
  - **#4 Testing** (Postman, etc)
  - **#3 Publish (to web)** (if not auto-pub'd in #1 or #2)
  - **#1D Deploy API server**
- #5 SDKs ??
- X Notes
-->

<!-- 
- **Document API usage and workflows**. I focused a lot of effort on this aspect of API documentation on previous customer projects. Detailed usage examples (variations of endpoint usage). Workflows (how the APIs interact), auth, etc. 
- (Swagger file or Postman collection, GraphQL schema). The swagger file can be created from code (and comments in code) or manually (editting a swagger file in a text editor such as swagger editor or Visual Studio code). 
-->
