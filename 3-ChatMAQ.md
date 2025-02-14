25.0214 [(Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

# Phase #3 Chat (MAQ/LLM/RAG)

Use LLM "chat" (on the middle in diagram below) (I've been working on learning-by-demo).
  - Use LLM/RAG and the "scraped" text from phase #2.
  - Create a "MAQ" (my asked questions, not FAQ) with LLM+RAG to create a Copilot-style chat bot.


That last point shows the immense value of AI that I have discovered while putting together the AI API sandbox. AI helps extract the useful content and give it to me in "MAQ" (my asked question) style: My questions answered specifically (including recommendations for my code). I don't have to spend hours/days sifting through endless verbiage that does not show me how to use the product. I simple ask Copilot. Revolutionary. 

NOTE: AI was not so useful when creating AI drones, because my real challenges were with the open-source-SW / Chinese-component drones that had limited useful documentation for the AI to "scrape".


<br><br> 

![image](https://github.com/user-attachments/assets/94f429f0-a537-4226-82d3-6b685b94d7d2)


<br><br> 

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






