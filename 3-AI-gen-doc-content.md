25.0218 [(Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)


<br> 

# Generate docs with AI (LLM reasoning)

Use LLM "reasoning" (on the right in diagram below) to research/collect/create initial doc content.


**See docx's [#314](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) and [#315](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) for my (failed) attempts 25.0213 to get demos for this to work (missing details).**





Note: I am currently investigating how to use AI (RAG/LLMs) to "scrape" text from wiki/docx's to auto-create the above text (wherever possible). This tech is new and a challenge to get working :) , but is really promising.

![image](https://github.com/user-attachments/assets/b3f4ead4-9bb1-4cf5-af54-b80a348e29a8)

<br> 
<br>

-----------------------------

<br> 
<br>











- 1 query


## 1 QUERY [MOVIE DB #317](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)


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


