*24.0923 (created 24.0908) [Gdrive](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)* 



## **This part of the ZiptieAI drone wiki focuses on APIs** 

This ZiptieAI wiki provides something that I could not find elsewhere in the internet: A comprehensive "getting started" with drones (and AI drones in particular). In the process, I did a lot of demos (built AI drones) and reorg'd this wiki probably 100 times. 

I do the same in this part for API docs. 

A big motivation for this was one my last projects, in which I created the following set of (obfuscated) documents:
  - Project doc plan [(_readmefirst_terry_docs_23.0901_24.0917.docx)](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1). Explains in detail the complete set of documents I created.
  - [Complete doc set](Complete-doc-set). Docs I created, including API tests, C# algorithm analysis, architecture, etc.
  - [5000 line Swagger file](5000-line-Swagger-file). I was not allowed to edit the code base, so I create (from scratch) this Swagger file based on a very large Postman collection of API tests (I created the collection by experimenting with the API).
 
The above is supposed to be the most complex part of the doc project. But, in this, the published version of the API was the real challenge. Without even asking my opinion (I was a contractor), the customer chose Archbee (a Gitbook knockoff), one of the worst doc tools I have ever used (it might be better now). I would never post the result (even if it was made public) as my work.

I've run into such problems before. So in this part, 
- I [demo a lot of API doc tools](63.0a-Demos) and
- (WIP) recommend what to use. 

<!-- 
The objective of this part is to describe and demo the Python/C# API ecosystem in a complete and very conceptually organized way (something I have not found elsewhere in the internet / Youtube) with:
- Links to (a few) demos of my previous work and hands-on demos of latest tools *(I can post almost nothing from my previous API docs contract jobs, so these demos will be ersatz examples of my work)*.
- Links to documents (on [Gdrive](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)) that describe step-by-step how to setup hands-on demos.

Gradually I will "flesh out" those documents and reorg this Wiki part as the core global concepts become more clear.
-->

## AI (GPT, CoPilot)
Using AI (ChatGPT, Copilot, etc; simple Google search is also AI) is not just a tool, but a focus of this part. For example, in **[63.1_#45_nodejs_swagger_gpt_codemify_v01_24.0922](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)** I used GPT (ChatGPT) to create NPM demos with Swagger. It worked great. Better than most tutorials. 

![image](https://github.com/user-attachments/assets/e4ed647c-78e1-4879-bda2-b7ff3a726965)


## Wiki pages in this part

- [Demos](63.0a-Demos) (my previous work and hands-on examples) 
- [Concepts](63.0b-Concepts)
- Hands-on examples for various toolsets ([Gdrive](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1) docs):
  - [63.1 API only](63.1-Create-API). These are API server examples that do not include API docs.
  - [63.2a API + (built-in) doc](63.2a-REST-Swagger). Creating API servers that include Swagger.
  - [63.2b Doc only](63.2b-Sphinx). APIs with no API server (Sphinx, etc).
  - [63.3 GraphQL](63.3-GraphQL)
  - [63.4 Test (Postman)](63.4-Postman)
  - [63.5 Doc only deploy](63.5-API-doc-deploy). For example, Swagger to Gitbook, NodeJS with Swagger to Railway.
  - [63.6 API deploy (maybe + built-in doc)](63.6-API-deploy). Deploying API servers (usually with docs).
  - [63.7 Other (PyPi, SDKs, etc)](63.7-SDKs)
- [63.X Notes](63.X-Notes)








<!-- =========================================================================================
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


