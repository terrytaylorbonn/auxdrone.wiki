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






<br><br> 

-------------------------







# RAG/LLM NOTES

GOAL1:
- Agent/RAG for ChatGPT 
- retrieves local doc/website for augmentation
- (must pay for tokens)

<br>

GOAL2: 
- UI interface to 
- local LLM 
- trained on API sandbox doc/website content
- (free, no tokens)

<br>


## 1 LLMs 

![image](https://github.com/user-attachments/assets/fbd2bd4d-8a6e-4bb4-bc8b-f392acb88f58)

https://www.youtube.com/shorts/FJtFZwbvkI4




<br>


## 2 AI agents

How to Build Effective AI Agents in Pure Python - Beginner Course [Dave Ebbelaar](https://www.youtube.com/@daveebbelaar) https://www.youtube.com/watch?v=bZzyPscbtI8

<br>

## 3 RAG

https://www.k2view.com/blog/rag-genai/#Enter-RAG

"[Retrieval-Augmented Generation](https://www.k2view.com/what-is-retrieval-augmented-generation) (RAG) is a generative AI framework that enhances the response capabilities of an LLM by retrieving and injecting into the LLM, fresh, trusted data from your very own knowledge bases and enterprise systems.Essentially, RAG enables LLMs to integrate public, external information with private, internal data to instantly formulate the most accurate answer possible.With RAG, LLMs can gain deep understanding into specific areas without having to be retrained – making it an efficient and cost-effective method to keep LLMs current, relevant, accurate, and helpful in various situations."

![image](https://github.com/user-attachments/assets/ab8849ff-8ae5-4f35-baab-6010f109cd50)

### Google "rag ai"

Retrieval-Augmented Generation (RAG) is an AI technique that combines generative AI models with information retrieval systems. This technique improves the accuracy and relevance of AI-generated text. 

How it works

- Search: RAG uses search algorithms to query external data sources, such as databases, knowledge bases, and web pages. 
- Pre-process: RAG pre-processes the retrieved information. 
- Integrate: RAG incorporates the pre-processed information into a pre-trained large language model (LLM). 
- Generate: The LLM uses the retrieved information to generate a response. 

Benefits

- RAG can produce more accurate and relevant responses. 
- RAG can be used to extend the capabilities of LLMs to specific domains. 
- RAG can be used to improve the output of LLMs without retraining the model. 

Limitations 

- The accuracy of RAG's responses depends on the quality of the data it pulls from.
- RAG can be computationally expensive.
- Adding a retrieval step to an LLM can increase latency.
- RAG can be used in many applications, including customer service, sales, marketing, and commerce. 

<br>

## Other diagrams

From: https://www.solulab.com/what-is-retrieval-augmented-generation/

![image](https://github.com/user-attachments/assets/b83ddccd-ee7f-445c-8ff1-69a21ac042cf)

![image](https://github.com/user-attachments/assets/5fe80f16-de2d-4f50-94c7-6f506b906e44)

![image](https://github.com/user-attachments/assets/3fc36d7f-5198-41b0-9dd8-251042b6dbe8)

<!--
![image](https://github.com/user-attachments/assets/ad583264-b41a-44a2-824a-326e7a72eaf1)

![image](https://github.com/user-attachments/assets/89d39955-1125-4256-977c-b6e7ab21ad14)
-->

<br><br>





