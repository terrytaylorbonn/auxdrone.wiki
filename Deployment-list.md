25.0131 

I reorg'd the deployment pages. 
See [Deployments](https://github.com/terrytaylorbonn/auxdrone/wiki/Deployments)

This page no longer maintained.

<br>

-----------

<br>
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
- 4 TODO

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


<br>

## 4 TODO

- [#283](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) express Dave 260mins
- [#101](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) dave nest.js + swag
- [#209](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) express node 15mins steele
- [#112](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) django dave 200mins (includes #109)
- [#114](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) Dj Swag Lhost
- Angular, Vue, Postgres


<br>




<!--
<br><br><br>


https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-tables
-->

