25.0205 [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

<br>

This page (created 25.0205) describes my plan to add RAG (retrieval augmented generation) to the ([MAIN](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-deployment) deployment. 

<br><br>

## #299 Demo test

Doc [#299_(OK)\_rag_ai_pydantic_COLE_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) describes how I implemented the RAG (retrieval augmented generation) demo from Cole Medin "The Future of RAG is Agentic - Learn this Strategy NOW" [Cole Medin](https://www.youtube.com/@ColeMedin) @ https://www.youtube.com/watch?v=_R-ff4ZMLC8.


<br><br>

## Why RAG?

(many of the following ideas below are my own, so not sure how much sense they make)

I want to get local docs that I create "injected" into ChatGPT. The user can use GPT instead of reading my docs. I could wait for GPT crawlers to get the info, but I thought there might be a better way.

After a few days of searching the internet, I think found what I am looking for: RAG. 
- G = Generate a (GPT) response.
- A = Augment the response with my own custom docs.
- R = Retrieve my content (that I put into a custom Supabase DB using my own crawler; demo'd in [#299](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)).


<br><br>

## My diagrams (first draft)

The normal method.

![image](https://github.com/user-attachments/assets/1f360612-3f6b-4295-805a-d30a4ed2ed0f)

<br>

With RAG added local context to the response.

![image](https://github.com/user-attachments/assets/dfe0d2db-a5b1-4fb2-ae9a-f2a5858a8767)



<br><br>

## Other diagrams

From: https://www.solulab.com/what-is-retrieval-augmented-generation/

![image](https://github.com/user-attachments/assets/b83ddccd-ee7f-445c-8ff1-69a21ac042cf)

![image](https://github.com/user-attachments/assets/ad583264-b41a-44a2-824a-326e7a72eaf1)

![image](https://github.com/user-attachments/assets/89d39955-1125-4256-977c-b6e7ab21ad14)



