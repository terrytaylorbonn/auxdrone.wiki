25.0202 [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

<br><br>

## #299 Demo test

Doc [#299_(OK)_rag_ai_pydantic_COLE_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) describes how I implemented the RAG (retrieval augmented generation) demo from Cole Medin "The Future of RAG is Agentic - Learn this Strategy NOW" [Cole Medin](https://www.youtube.com/@ColeMedin) @ https://www.youtube.com/watch?v=_R-ff4ZMLC8.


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

This is the normal method.

![image](https://github.com/user-attachments/assets/80718a68-c3b4-4e2d-b1fd-678259d90ead)

Here RAG adds local context to the response.

![image](https://github.com/user-attachments/assets/7ab13bac-6605-48f8-ba6a-3cd871d0ce34)



<br><br>

## Concepts

From: https://www.solulab.com/what-is-retrieval-augmented-generation/

![image](https://github.com/user-attachments/assets/b83ddccd-ee7f-445c-8ff1-69a21ac042cf)
