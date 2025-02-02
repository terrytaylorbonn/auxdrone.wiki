25.0202 [(Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

<br>

#### This deployment is a WIP.

<br>

The diagram below shows the different components/tech that are part of the main demo [#290](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO). The goal is to step-by-step build all components  
- focusing on demo'ing all aspects of the API-docs/APIs and  
- using AI (Copilot) as much as possible.

![image](https://github.com/user-attachments/assets/642bea98-6036-4485-81e3-2b846bcf9291)

<br>

# URLs 

NOTE: 
- This demo is deployed on a Render.com free plan. The URL goes inactive on Render after a short period of inactivity. So the first time you try to open the URL it may take up to 1 minute to spin up.
- **Some functional updates may not have been deployed to onrender.com yet.**

| # | Type | URL |
| ---- | ---- | ---- |
| 1a | Swagger doc | [two90-express-vite-neupane.onrender.com/api-docs](https://two90-express-vite-neupane.onrender.com/api-docs/) |
| 1b | REST API | [two90-express-vite-neupane.onrender.com/api](https://two90-express-vite-neupane.onrender.com/api) |
| 2a | GraphQL doc | (localhost:8080/graphql) |
| 2b | GraphQL API | (localhost:8080/graphql) |
| 3 | Backend | [two90-express-vite-neupane.onrender.com](https://two90-express-vite-neupane.onrender.com/) |
| 4 | DB Mongo | cluster0.elj3r.mongodb.net/techNotesDB |
| 5 | Frontend | [two90b-vite-neupane.onrender.com](https://two90b-vite-neupane.onrender.com/) |

<br>

# Implemented (very basic) thus far
- 1a Swagger UI
- 1b REST API
- 2a GraphiQL UI
- 2b GraphQL API
- 3 Backend 
- 4 DB Mongo 
- 5 Frontend
  - Simple return data from api root.
  - REST endpoints
  - GraphQL mutation (written to Mongo)
- 6 Security
  - JWT (basic demo working 25.0201)
  - Authentication (TODO)
  - Authorization (TODO)
- 7 Mocking (TODO)
- 8 API management (?) (TODO)





<br>

## 1a Swagger doc

![image](https://github.com/user-attachments/assets/d120195e-6467-4cd7-9ac3-33053013172a)

<br>

## 1b REST API

![image](https://github.com/user-attachments/assets/6a60a8db-cbd2-4d69-ba1c-0e78c788463f)

<br>

## 2a GraphQL doc

![image](https://github.com/user-attachments/assets/842b7a39-8e36-4801-9114-15491f97c5b2)


<br>

## 2b GraphQL API

![image](https://github.com/user-attachments/assets/c7723b30-ef0a-4784-904a-ad4171c4c82a)


<br>

## 3 Backend 

<br>

## 4 DB Mongo 

![image](https://github.com/user-attachments/assets/1712dac6-ccb2-42be-a5bb-a47b5a0e6837)


<br>

## 5 Frontend

![image](https://github.com/user-attachments/assets/db22d3bc-b5d0-4df0-8129-e15424058214)

Simple return data from api root.

![image](https://github.com/user-attachments/assets/b3690239-e8cf-4333-a308-d6377d3a3256)

### REST endpoints

Entering URL, HTTP VERB, JSON and POST

![image](https://github.com/user-attachments/assets/947ff86f-48b5-43ab-9a49-3a00cdef3a8b)

![image](https://github.com/user-attachments/assets/d05b007b-7e38-4e11-a183-2440c0d8205f)

### GraphQL mutation (written to Mongo)

![image](https://github.com/user-attachments/assets/cad93a63-f550-4ea8-8143-1d5ca6e7918a)

![image](https://github.com/user-attachments/assets/d85dcedb-4fbc-4378-96aa-009309ffe849)

## 6 Security


### JWT (basic demo working 25.0201)

A basic demo of JWT login. Some rough edges, but works, and all done following Copilot prompts. 

![image](https://github.com/user-attachments/assets/645438ff-bef6-428b-9c4b-50162fe58f65)  ![image](https://github.com/user-attachments/assets/c5163cf7-14dc-4181-a953-eb978f5296b5)



### Authentication (TODO)

### Authorization (TODO)

