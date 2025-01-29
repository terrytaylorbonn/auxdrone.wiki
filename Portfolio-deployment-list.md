25.0128 [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

<!-- 
- https://nine01-devtamin.onrender.com
- https://nine01-devtamin.onrender.com/api/products
- FRONT2 (FULL) https://nine01-2b-react-for-node-api.onrender.com/
- MONGO devtamin:<password>@cluster0.kgsq0z2.mongodb.net/Node-API -->


# Deployment list

<br> 

### NOTE: URLs below may take up to 1 minute to spin up the first time (free plans). If the URL does not work, try again a minute later.

<!-- 
*This is DRAFT. At first I did a lot of hands-on demos, just to explore. Now going back, (1) doing inventory, (2) adding API to BE, (3) using API in FE, (4) adding swagger, (5) deploying, (6) updating existing docx's and this page, etc etc .... will take a while.*  -->

<br>

These demos are currently quite basic. My goal is to have something ready around mid-2025.

- TODO
- CURRENT (diagram)
- CURRENT (tables) 


<br>

## TODO

- #283 express Dave 260mins
- #101 dave nest.js + swag
- #209 express node 15mins steele
- #112 django dave 200mins (includes #109)
- #114 Dj Swag Lhost
- Angular, Vue, Postgres


<br>

## CURRENT (diagram)



![image](https://github.com/user-attachments/assets/7efaa5bd-74de-4ae1-93fa-f51963978037)

<br>

## CURRENT (tables) 

The tables below list the
- **1 Swagger (GQL)**
- **2 APIs (REST/GQL)**
- 3 Backends and any "linked" DBs
- 4 DBs 
- 5 Frontends (and any "linked" (displayed in FE UI) backends)

<br>

### NOTE: URLs below may take up to 1 minute to spin up the first time (free plans). If the URL does not work, try again a minute later.

<br>

### 1 Swagger (GQL)

| Backend | Type | URL |
| ------------- | ---- | ------- | 
| 290 | Swagger | two90-express-vite-neupane.onrender.com/api-docs | 290 |
| 901 | swagger  | nine01-devtamin.onrender.com/api-docs |
| 244 | swagger | LH:8080/products-api/v1/ui/#/Products/get_all_products  |
| 238 | swagger | render-flask-deployment-qg5s.onrender.com/swagger  |


<br>



### 2 APIs (REST/GQL)

Most API are incomplete (limited endpoints). See the swagger for which endpoints are implemented.

| Backend | Type | URL |
| ------------- | ---- | ------- | 
| 290 | REST | two90-express-vite-neupane.onrender.com/api/create |
| 901 | REST | nine01-devtamin.onrender.com/api/products |
| 240 FE | REST | LH:8000/example/external-api |
| 244 | REST | LH:8080/products-api/v1/products |
| 238 | REST | POST render-flask-deployment-qg5s.onrender.com/add |



<br>


### 3 Backends

| Backend | Type | Deploy | Status | URL | Linked DB |
| ------------- | ------- | ------ | --- | --- | --- |
| 290 | EN | Render | OK | two90-express-vite-neupane.onrender.com | techNotesDB |
| 901 | EN | Render | OK | xxx | ?? |
| 244 | Flask (gen'd by SwaggerHub from yaml) | Lhost? | ?? | xxxx | ?? |
| 238 | Flask | Render | OK | render-flask-deployment-qg5s.onrender.com/?  | --- |
| 261 | ENM | Render | OK | xxx | xxx |

<br>

### 4 DBs

*Maybe in future mix and match these; for now just list with the backend*

| Type | DB | 
| ------- | ------ |
| Mongo | cluster0.kgsq0z2.mongodb.net/Node-API |
| Mongo | cluster0.elj3r.mongodb.net/techNotesDB |

<br>

### 5 Frontends

| Frontend   | Type    | Deploy | Status | URL                                      | Linked backend |
| --- | ---     | ---    | ---    | ---                                      | ---               |
| 901a | React | Render | OK     | nine01-devtamin.onrender.com     | 901               |
| 901b | React | Render | OK     | nine01-2b-react-for-node-api.onrender.com     | 901               |
| 240 | Django (gen'd from Vercelemplate) | Lhost? | ??     | ??     | 244               |
| 267 button "Swagger" in footer | React   | Render | OK     | two67-tailwind.onrender.com      | 238 /swagger (25.0122)   |
| 261 | React   | Render | OK     | technotes-msxi.onrender.com      | 261               |


<br>

<!--
<br><br><br>


https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-tables
-->

