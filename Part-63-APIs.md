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
