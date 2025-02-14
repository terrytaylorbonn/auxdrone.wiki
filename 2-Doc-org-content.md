25.0214 [(Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

[Phase #2 Doc org/content](2-Doc-org-content).  This where the tech writer, product owner, marketing etc write the text/diagrams. 
  - This wiki and the Gdrive lab notes are the basis for much of the "starter" text.
  - API text. Detailed tech descriptions of API usage (I typically wrote much of the original on my previous projects after extensive Postman testing). Includes
    - API comments in code and swagger.yaml
    - API code boxes (try) in dev site
    - Postman collections/docs, etc
    - All of the above for GraphQL
  - Web site text (non-API text) for text sites such as
    - Quick start (one of the first docs I like to create on any project)
    - User guide
    - Dev site (developer.xxx.com) 
    - Main webpage (marketing) 

<br> 

# Generate docs with AI (LLM reasoning)

Use LLM "reasoning" (on the right in diagram below) to research/collect/create initial doc content.


**See docx's [#314](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) and [#315](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) for my (failed) attempts 25.0213 to get demos for this to work (missing details).**





Note: I am currently investigating how to use AI (RAG/LLMs) to "scrape" text from wiki/docx's to auto-create the above text (wherever possible). This tech is new and a challenge to get working :) , but is really promising.

![image](https://github.com/user-attachments/assets/b3f4ead4-9bb1-4cf5-af54-b80a348e29a8)

<br> 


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





