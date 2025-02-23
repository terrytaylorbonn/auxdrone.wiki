25.0218 [(Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

When I started the API Sandbox (Sep 2024), it did not include AI. At that time I was also taking a local college course in SW dev (python), and AI was discouraged, considered to be cheating (although it was obvious the prof himself was using it).

Now AI is a central focus of the (renamed in Jan '25) AI API Sandbox.

The goal of this section is to describe demos (see sections 0.1 - 0.4) AI usage that could possibly be used in section [3 workflow phases](https://github.com/terrytaylorbonn/auxdrone/wiki/Concepts-(API-sandbox)-v2). Later I will use a few of these demos as the basis for AI usage demos in the [MAIN](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-deployment) deployment.









- 1 query
- 2 chat

## 1 QUERY [#317](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)


### 1.1 local DB

![image](https://github.com/user-attachments/assets/25ec464f-53d9-41dd-b3b0-94f12ce1be57)

### 1.2 sentence transformer

![image](https://github.com/user-attachments/assets/2c022e73-9f55-4b13-8c2f-8ce84b71dde5)

### 1.3 generated embeddings

![image](https://github.com/user-attachments/assets/6787158b-8eaa-4362-8bef-99bb19fae699)

![image](https://github.com/user-attachments/assets/9ed9f95a-ea44-4a1a-9749-e0876379e443)

### 1.4 mongo vector search index

![image](https://github.com/user-attachments/assets/d9f8029d-b2bb-44cb-a1f7-3536319fe882)

### 1.5 generate embedding for query and return results

Note: limited results because vectors only for limited DB entries to avoid costs... but it works.

![image](https://github.com/user-attachments/assets/926ed1e4-e056-44cb-acfb-8241e37fbbc4)





## 2 CHAT