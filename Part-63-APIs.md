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












