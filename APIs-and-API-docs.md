*24.1030 (0930, created 24.0908) [Gdrive](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)* 



<br><br><br><br><br>
<br><br><br><br><br>
<br><br><br><br><br>
<br><br><br><br><br>
<br><br><br><br><br>
<br><br><br><br><br>

----

24.0930 Add these
- (19.09!/GIT/2400) Autogenerating Swagger Documentation with Node & Express [Beyond Hello World](https://www.youtube.com/@beyondhelloworld5089) https://www.youtube.com/watch?v=apouPYPh_as
- (21.01/GIT/2500) NodeJS Swagger API Documentation Tutorial Using Swagger JSDoc [Maksim Ivanov](https://www.youtube.com/@satansdeer1) https://www.youtube.com/watch?v=S8kmHtQeflo <br>  ![image](https://github.com/user-attachments/assets/5605971a-c5a6-4764-9c90-1c56b4df47fa)
- Johson https://tomjohnson1492.gitbooks.io/documenting-rest-apis/content/publishingapis/pubapis_swagger_intro.html


## Wiki pages in this part

- [Demos](63.0a-Demos) (my step-by-step hands-on examples) 
- [Concepts](63.0b-Concepts) (with diagrams)
- Hands-on examples for various toolsets ([Gdrive](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1) docs):
  - **[63.1 API only](63.1-Create-API). These are API server examples that do not include API docs.
  - [63.2a API + (built-in) doc](63.2a-REST-Swagger). Creating API servers that include Swagger.
  - [63.2b Doc only](63.2b-Sphinx). APIs with no API server (Sphinx, etc).
  - [63.3 GraphQL](63.3-GraphQL)
  - [63.4 Test (Postman)](63.4-Postman)
  - [63.5 Doc only deploy](63.5-API-doc-deploy). For example, Swagger to Gitbook, NodeJS with Swagger to Railway.
  - **[63.6 API deploy (maybe + built-in doc)](63.6-API-deploy). Deploying API servers (usually with docs).
  - **[63.7 Other (PyPi, SDKs, etc)](63.7-SDKs)
- [63.X Notes](63.X-Notes)

** *API tools (FastAPI, Flask, etc) and SDKs are included in this part although they are not documentation. I will probably move these to a new part in this wiki at some point in the future.*



## **The importance of API doc tools** 

The ZiptieAI drone wiki provides something that I could not find elsewhere in the internet: A complete basic set of "getting started" docs for the core workflows for building AI drones. This part (63) was originally meant to show only the basics for (creating and) documenting APIs used in drones. 

However, I decided to try to create more comprehensive coverage of API documentation, far beyond what is needed for simple drone projects. There are 2 reasons for this:
- My job search focuses on API doc projects.
- I need to demo my API doc expertise.

I need to demo my expertise (and working style) using this site because the deliverables for contract jobs I recently worked on (1) were not made public and (2) were not 100% examples of my own work. For example, in a recent contract job I created a full set of [API documents](Complete-doc-set) that included a [5000 line Swagger file](5000-line-Swagger-file) that I created manually (I could not edit the code base) based on a large Postman collection of my own extensive API tests. The docs and the Postman tests should have been the most complex part of the doc project. But by far the biggest challenge was working with Archbee, the API doc publishing tool the customer selected (Archbee is not in the list of docs tools on this wiki). The resulting API docs were not something I would claim as my own work.

The right choice of API doc tools is critical. In this part I
- [demo](63.0a-Demos) a lot of API doc tools,
- describe (my understanding of) basic API [concepts](https://github.com/terrytaylorbonn/auxdrone/wiki/63.0b-Concepts), and
- (future) recommend what to use. 


## AI tools (GPT, CoPilot) as API doc tools
AI tools (such as ChatGPT and Copilot) are also important API doc tools. For example, in the docx **[63.1_#45_nodejs_swagger_gpt_codemify](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)**, GPT (ChatGPT) provided excellent directions (simple numbered steps for core workflow examples, something official product documentation for some reason rarely provides). 

![image](https://github.com/user-attachments/assets/e4ed647c-78e1-4879-bda2-b7ff3a726965)

## (Extra docs)

Getting a bit distracted with some other topics. AWS, networking.
Not really a part of API docs.

Filenames are __#1xx_...docx

![image](https://github.com/user-attachments/assets/892f869b-6baa-4d5a-bf88-2080c1472d34)




<!-- =========================================================================================



The objective of this part is to describe and demo the Python/C# API ecosystem in a complete and very conceptually organized way (something I have not found elsewhere in the internet / Youtube) with:
- Links to (a few) demos of my previous work and hands-on demos of latest tools *(I can post almost nothing from my previous API docs contract jobs, so these demos will be ersatz examples of my work)*.
- Links to documents (on [Gdrive](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)) that describe step-by-step how to setup hands-on demos.

Gradually I will "flesh out" those documents and reorg this Wiki part as the core global concepts become more clear.


- Demos (my previous work and hands-on examples)
- Concepts
- Hands-on examples for various toolsets ([Gdrive](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1) docs):
  - 0 Config server (no API)
  - 1 Create API (may have docs)
  - 2 Create API docs (if not created with API (1))
  - 3 Test (Postman)
  - 4 Publish API docs (to web)
  - 5 Deploy API server
  - 6 OTHER (PyPi, SDKs, etc)
- Notes

<br>

-->


