25.0223 (0214) [(Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

# 4.5 RAG

(was 3 Chat (CusSup) (MAQ/LLM/RAG))

## Why RAG?

(many of the following ideas below are my own non-expert concepts; not sure if they are correct)

I want to get local docs that I create "injected" into ChatGPT. The user can use GPT instead of reading my docs. I was not sure this was possible.

After a few days of searching the internet, I think found what I am looking for: RAG. 
- G = Generate a (GPT) response.
- A = Augment the response with my own custom docs.
- R = Retrieve my content (that I put into a custom Supabase DB using my own crawler; demo'd in [#299](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)).


<br><br>

## My diagrams (first draft)

The normal method.

![image](https://github.com/user-attachments/assets/db83463d-8e02-49a5-83b8-4d72d8d06897)

<br>

With RAG added local context to the response.

![image](https://github.com/user-attachments/assets/675374d8-13be-4440-a87f-d2667a95728d)

<br>

-----------------


<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>


![image](https://github.com/user-attachments/assets/10527458-7591-4ed3-bb06-ee8c986aa2ed)




\* "scrape" = use AI tools to crawl over info sources (planning docs, docx's, lab notes) to collect info.

About using AI: If you automate too much of dev and writing with AI, then you might end up like someone with an AI driven (battery powered) car:
  - You have no control over whats under the hood.
  - Only a real expert can fix anything.
  - The AI may fail (and leave you stranded or worse).

I want to use only as much AI as currently is reasonable (with eyes on the future).




![image](https://github.com/user-attachments/assets/fa4e994b-943f-4a81-b91c-a44d20c020c1)




<br><br>

-------------------------


# #299 Demo test

Doc [#299_(OK)\_rag_ai_pydantic_COLE_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) describes how I did the RAG (retrieval augmented generation) demo from Cole Medin "The Future of RAG is Agentic - Learn this Strategy NOW" [Cole Medin](https://www.youtube.com/@ColeMedin) @ https://www.youtube.com/watch?v=_R-ff4ZMLC8.

### With RAG (localhost) 

![image](https://github.com/user-attachments/assets/8f347262-1531-417f-8649-d620bafcf57a)

![image](https://github.com/user-attachments/assets/13f4b007-0b7c-4af6-b2ca-5e8123510aff)

### Without RAG 

![image](https://github.com/user-attachments/assets/7ad33cb8-62f0-4f53-b292-a2daae17fc90)

![image](https://github.com/user-attachments/assets/de963214-14a3-43ad-819f-01889a76bc4e)





<br><br> 

-------------------------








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


