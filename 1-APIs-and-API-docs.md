25.0108 [Doc URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-doc-deployments) [Stack URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Stack-deployments) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), [Git](https://github.com/terrytaylorbonn?tab=repositories)


APIs/API-docs (on local machine):
- [1.0 Concepts](1.0-API-concepts). Conceptual overview of APIs, API docs, API evolution.
- [1.1 APIs](1.1-APIs). Building APIs 
  - without frameworks (Nodejs?) 
  - with frameworks (Hono, Django, Netlify, Nextjs, Nestjs, Nodejs, Flask, FastAPI, etc).
  - using deploy platform (creating the basic API skeleton with Vercel, Netlify, etc (#2 in diagram below).
- [1.2 API-docs](1.2-API-docs). Creating API docs
  - Swagger / manual
  - Swagger / annotations
  - Swagger / autogen (from code)
  - REST other (Sphinx)
  - GraphQL


<!--
Focus on the API-doc tools/libraries. **Discover/use tools that created some great API sites (such as nodejs docs).**
- [1.3 API/API-doc integration](1.3-API-and-API-doc-integration). Building API docs from code (inline comments).
-->


<br> 

![image](https://github.com/user-attachments/assets/23c932c0-8236-46d6-8d53-a3c0d58f2ec3)



<!-- ========================================================================. 
![image](https://github.com/user-attachments/assets/a6535cb8-33b4-45f6-8682-c0ccb837adfd)
- [1.0 Django](https://github.com/terrytaylorbonn/auxdrone/wiki/1.1b-Django). Currently taking a course with Django as the final project.

--> 

<!-- - [1.1 API-doc only](1.1-API-doc-only). Displaying Swagger files with tools such as Swagger or Sphinx. 
- [1.2 API only](1.2-API-only). Adding an API to starter code. Starter code is usually generated using CLI or Vercel, Netlify, etc.  
- [1.3 (API +) API-doc](1.3-API-with-API-doc). Adding API docs (Swagger) to the code. 
- [1.4 Swagger](https://github.com/terrytaylorbonn/auxdrone/wiki/1.4-Swagger). (TODO) Detailed examples of OpenAPI/Swagger coding.
- [(1.5 API todo)](https://github.com/terrytaylorbonn/auxdrone/wiki/1.5-API-todo) (my notes)
-->














<!--

   - Swagger docs can be published by sending to a host server that publishes
     - Without app server (for example: Gitbook)
     - With app server (such as NPM) (for example: Railway)  
   - Swagger docs can also be published witin the app deployed on an app server. 



![image](https://github.com/user-attachments/assets/d06ebdb3-44c9-4947-af58-c124dbf64c1f)
![image](https://github.com/user-attachments/assets/432c349f-d94a-4ff7-93da-7f8032df40fc)
![image](https://github.com/user-attachments/assets/89a5285d-5f8c-4f86-bd38-bac6f0464285)
![image](https://github.com/user-attachments/assets/dc33996e-b350-4e52-b437-b3d099f5fb2e)
![image](https://github.com/user-attachments/assets/6ffeafa8-00f9-4e99-ab54-4ad4623be549)
-->







<br><br><br><br><br>
<br><br><br><br><br>
<br><br><br><br><br>
<br><br><br><br><br>
<br><br><br><br><br>
<br><br><br><br><br>

--------------------

### [63.3 GraphQL](63.3-GraphQL)

GraphQL basically does the following (my understanding; if I am correct, then I dont understand why I never seen such a straightforward description anywhere, especially from official GraphQL docs):

- The query tool is used to create a query that specfies a tree of only the objects needed.
- Query is sent to the Apollo server.
- Apollo server executes the REST commands required to get all the required objects.
- Apollo "distills" the content to send back to the query tool


![image](https://github.com/user-attachments/assets/e52d5042-316f-49a2-9b70-f4032ba62c4d)


### [63.4 Test (Postman)]

Postman is used to test the API endpoints. Postman is like a browser that allows you to control things "under the hood". Postman can
- Send URL requests like the browser
- View and control request/response parameters (like browser F10 dev tools)
- Main a history of commands (like browser history) and request/response details

![image](https://github.com/user-attachments/assets/7d94a895-c9f5-4dcf-9e4f-628515e6e8e1)


-------------

# 2 API doc workflows

### Pie in the sky workflows 
- Design APIs first with Swagger before coding (no one does this).


### Ideal workflows 
- Create (basic) APIs.  
- Create API definitions / schemas from code. 
- Publish API docs (hosting sites, Railway, AWS, Gitbook, Heroku, etc).



### Real-world API doc workflows 

The following has been the typical workflow for my recent projects:
1. Collect the existing API docs (what little existed).
1. Learn the API hands on (using Postman/Swagger) with minimal assistance.
1. Make my work available internally (usually via simple a tool like a Github wiki).
1. Create hands-on quick start / getting started docs (with examples, examples, examples). 
1. Create a conceptual explanation of the big picture.
1. Create a sanitized/obfuscated version of API (generate from code or (my preference) edit the swagger file directly).
1. Publish the API (first internally, then externally) in something like Gitbook, a React app, etc.

The API docs I created provided details about the options, workflows, and prerequisites for endpoints. Documenting special cases that often are difficult to specify with just a swagger file. 

All projects were successful. However
- Published output was only made available to customers (not public) or the product failed.
- My working docs were the confidential property of the client.  
- I did not record the details of what I did. That last day on the project always came much quicker than I expected.

<br> 


----

24.0930 Add these
- (19.09!/GIT/2400) Autogenerating Swagger Documentation with Node & Express [Beyond Hello World](https://www.youtube.com/@beyondhelloworld5089) https://www.youtube.com/watch?v=apouPYPh_as
- (21.01/GIT/2500) NodeJS Swagger API Documentation Tutorial Using Swagger JSDoc [Maksim Ivanov](https://www.youtube.com/@satansdeer1) https://www.youtube.com/watch?v=S8kmHtQeflo <br>  ![image](https://github.com/user-attachments/assets/5605971a-c5a6-4764-9c90-1c56b4df47fa)
- Johson https://tomjohnson1492.gitbooks.io/documenting-rest-apis/content/publishingapis/pubapis_swagger_intro.html


## Wiki pages in this part

- [Demos](63.0a-Demos) (my step-by-step hands-on examples) 
- [Concepts](63.0b-Concepts) (with diagrams)
- Hands-on examples for various toolsets ([Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) docs):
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
AI tools (such as ChatGPT and Copilot) are also important API doc tools. For example, in the docx **[63.1_#45_nodejs_swagger_gpt_codemify](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)**, GPT (ChatGPT) provided excellent directions (simple numbered steps for core workflow examples, something official product documentation for some reason rarely provides). 

![image](https://github.com/user-attachments/assets/e4ed647c-78e1-4879-bda2-b7ff3a726965)

## (Extra docs)

Getting a bit distracted with some other topics. AWS, networking.
Not really a part of API docs.

Filenames are __#1xx_...docx

![image](https://github.com/user-attachments/assets/892f869b-6baa-4d5a-bf88-2080c1472d34)




<!-- =========================================================================================



The objective of this part is to describe and demo the Python/C# API ecosystem in a complete and very conceptually organized way (something I have not found elsewhere in the internet / Youtube) with:
- Links to (a few) demos of my previous work and hands-on demos of latest tools *(I can post almost nothing from my previous API docs contract jobs, so these demos will be ersatz examples of my work)*.
- Links to documents (on [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)) that describe step-by-step how to setup hands-on demos.

Gradually I will "flesh out" those documents and reorg this Wiki part as the core global concepts become more clear.


- Demos (my previous work and hands-on examples)
- Concepts
- Hands-on examples for various toolsets ([Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) docs):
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


