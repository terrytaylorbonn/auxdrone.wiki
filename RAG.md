25.0206 [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

<br>

This page (created 25.0205) describes my plan to add RAG (retrieval augmented generation) to the [MAIN](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-deployment) deployment. See also [4.0 AI agents (WIP)](https://github.com/terrytaylorbonn/auxdrone/wiki/4.0-AI-agents).

<br><br>

## #299 Demo test

Doc [#299_(OK)\_rag_ai_pydantic_COLE_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) describes how I did the RAG (retrieval augmented generation) demo from Cole Medin "The Future of RAG is Agentic - Learn this Strategy NOW" [Cole Medin](https://www.youtube.com/@ColeMedin) @ https://www.youtube.com/watch?v=_R-ff4ZMLC8.

### With RAG (localhost) 

![image](https://github.com/user-attachments/assets/8f347262-1531-417f-8649-d620bafcf57a)

![image](https://github.com/user-attachments/assets/13f4b007-0b7c-4af6-b2ca-5e8123510aff)

### Without RAG 

![image](https://github.com/user-attachments/assets/7ad33cb8-62f0-4f53-b292-a2daae17fc90)

![image](https://github.com/user-attachments/assets/de963214-14a3-43ad-819f-01889a76bc4e)


<br><br>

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

## Other diagrams

From: https://www.solulab.com/what-is-retrieval-augmented-generation/

![image](https://github.com/user-attachments/assets/b83ddccd-ee7f-445c-8ff1-69a21ac042cf)

![image](https://github.com/user-attachments/assets/5fe80f16-de2d-4f50-94c7-6f506b906e44)

![image](https://github.com/user-attachments/assets/3fc36d7f-5198-41b0-9dd8-251042b6dbe8)

<!--
![image](https://github.com/user-attachments/assets/ad583264-b41a-44a2-824a-326e7a72eaf1)

![image](https://github.com/user-attachments/assets/89d39955-1125-4256-977c-b6e7ab21ad14)
-->


