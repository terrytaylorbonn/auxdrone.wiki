25.0123 [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

This page describes the end goal of this site (a set of portfolio deployments; see the [current list](Portfolio-deployment-list)).

- 1 The latest evolutionary iteration of SW dev
- 2 My (ever evolving) goals with the API sandbox 
- 3 AI engine optimization [(AIEO)](4.0-API-AI-optimization)
- 4 Implementation (9 steps)
- 5 List of deployments (frontends, backends, and DBs)
- 6 Details for selected examples (currently very basic)

<br>

## 1 The latest evolutionary iteration of SW dev  

The latest generation of "AI" (search and code-complete) tools will change SW dev. The number of dev workers will increase (not decrease) as SW dev tools go through another evolutionary iteration (a process that has been going on for decades). Human activity in SW dev will move to a higher abstraction level with higher levels of productivity and employment (the recently announced $500 billion investment in AI is just the beginning).


![image](https://github.com/user-attachments/assets/db0e03a8-7d7a-41ed-8573-b4ec1197c2b1)

https://youtu.be/aTXdXIEFx6c?t=479

<br>

![image](https://github.com/user-attachments/assets/daeff7bd-987f-4322-93b3-0020db5cda38)


<br>

## 2 My (ever evolving) goals with the API sandbox 

My current goal (for mid 2025) is a set of **tech demo** deployments for a portfolio. These deployments would not be the typical "stacks", but as shown in the diagram below "linked"
- Frontends (each with links to multiple backends (data and swagger))
- Backends (with Swagger / GraphQL) (each with links to multiple DBs)
- DBs

**The focus is on using AI tools to quickly spin up flexible deployments of interlinked frontends, backends, and DBs.**

<br>

![image](https://github.com/user-attachments/assets/a2cc614f-eeee-400f-b399-205b79a2a733)

<br>

## 3 AI engine optimization [(AIEO)](4.0-API-AI-optimization)

How to get your product docs / API-docs optimized for AI code tools (Copilot, ChatGPT, etc). Something like apisjson.org to allow crawlers to find/integrate good structured content about the API into training data for major AI tools.


<br>



## 4 Implementation (9 steps)


My initial thinking is there will be 9 possible stages of building the infrastructure, API, and API docs: 
- 1 Backend
- 2 DB
- 3 REST API
- 4 Frontend (integrates the REST API)
- 5 Swagger 
- 6 GraphQL backend
- 7 GraphQL UI 
- 8 API docs (for complete REST API descriptions (what swagger does not cover) or for GraphQL)
- 9 AIEO (AI engine optimization)
 
<br>

![t1-3_components_v01_25 0122 drawio](https://github.com/user-attachments/assets/070cba66-ce2c-42f5-956d-2223afb62d47)

<br>



## 5 List of deployments (URLs)

<br>

How exactly to document all of this will become more clear with time. This section shows my current thinking. The tables below list the
- 5.1 Frontends and any "linked" backends (linked = displayed in frontend UI)
- 5.2 Backends and any "linked" databases
- 5.3 DBs 

*NOTE: URLs below may take up to 1 minute to spin up the first time (free plans).* 

Again, these demos are currently quite basic. My goal is to have something ready around mid-2025.

<br>

### 5.1 Frontends

| Frontend   | Type    | Deploy | Status | URL                                      | Linked backend |
| --- | ---     | ---    | ---    | ---                                      | ---               |
| 901 | React   | Render | OK     | https://nine01-devtamin.onrender.com     | 901               |
| 267 button "Swagger" in footer | React   | Render | OK     | https://two67-tailwind.onrender.com      | 238 /swagger (25.0122)   |
| 261 | React   | Render | OK     | https://technotes-msxi.onrender.com      | 261               |

<br>

### 5.2 Backends

| Backend | Type | Deploy | Status | URL | Linked DB |
| ------------- | ------- | ------ | --- | --- | --- |
| 901 | ENM | Render | OK | https://xxx | xxx|
| 238 | Flask | Render | OK | https://render-flask-deployment-qg5s.onrender.com/swagger  | xxx |
| 261 | ENM | Render | OK | https://xxx | xxx |

<br>

### 5.3 DBs

*Maybe in future mix and match these; for now just list with the backend*

| DB  | Type | Deploy | 
| ------------- | ------- | ------ |
| xx | xx | xx |
| xx | xx | xx |


<br>

To add: #283 express Dave 260mins, 101 dave nest.js + swag, #209 express node 15mins steele, #112 django dave 200mins (includes 109), Angular, Vue, Postgres. 

<br>


## 6 Details for selected examples (currently very basic)

<br>


### 6.1 #267 frontend footer button "Swagger" -> 238 backend swagger 25.0122

![image](https://github.com/user-attachments/assets/3e24d93d-dd0f-4c00-be40-ff2e40a23cee)

<br>


### 6.2 #901 fronted (need to add button!) + 901 backend swagger 25.0119

25.0117 basic deployed MERN frontend/backend working 
- React front end (shown below) 
- Express/Node backend 
- Mongo DB

![image](https://github.com/user-attachments/assets/5cfba9b8-d02e-4788-ad9d-31d84d885bd7)




25.0119 added the swagger 
- calls endpoint in mongo / actual data returned

![image](https://github.com/user-attachments/assets/869730b1-e1c3-4d41-9094-c9cc0e0fb1d2)

<br>

https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-tables



<!--
draw.io
png
![portfolio_v01_25 0114](https://github.com/user-attachments/assets/fc1788d9-9d48-4e95-be7b-721af9f5307e)

svg
![portfolio_v01_25 0114](https://github.com/user-attachments/assets/b8f58f9a-f68e-47c6-861e-c776888588a3)
-->