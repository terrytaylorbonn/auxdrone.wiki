*24.0924 (created 24.0908) [Gdrive](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)* 



## **The importance of API doc tools** 

This wiki provides something that I could not find elsewhere in the internet: A complete basic set of "getting started" docs for the core workflows for building AI drones. This part (63) was (originally) meant to show only the basics for (creating and) documenting APIs used in drones.

This part, however, goes beyond presenting a complete set of basic examples, and instead focuses more on a comprehensive coverage of API docs. Because the focus goes beyond what is needed just for drones.

A big motivation for doing things this way (not following the general content guidelines for an AI drone wiki) was a recent contract job in which I created a full set of [API documents](Complete-doc-set) for a new SW product. Those documents included a [5000 line Swagger file](5000-line-Swagger-file) that I created manually (I could not edit the code base) based on a large Postman collection of my own API tests. The docs and the Postman tests should have been the most complex part of the doc project. But publishing the API docs was by far the biggest challenge because of the tool selected by the customer (Archbee, one of the worst doc tools I have ever used). The result was not something I would claim as my own work.

The right choice of API doc tools is critical. In this part I
- [demo a lot of API doc tools](63.0a-Demos) and
- (WIP) recommend what to use. 


## AI tools (GPT, CoPilot)
AI tools (such as ChatGPT, Copilot, etc; simple Google search is also AI) are also critical API doc tools. For example, in **[63.1_#45_nodejs_swagger_gpt_codemify_v01_24.0922](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)** I used GPT (ChatGPT) to create NPM demos with Swagger. It worked great. Better than most tutorials. 

![image](https://github.com/user-attachments/assets/e4ed647c-78e1-4879-bda2-b7ff3a726965)


## Wiki pages in this part

- [Demos](63.0a-Demos) (my step-by-step hands-on examples) 
- [Concepts](63.0b-Concepts)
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

** *API tools (FastAPI, Flask, etc) and SDKs are included in this part although they are not documentation. I will probably move these to a new part in this wiki at some point, but for now just park them here.*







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


