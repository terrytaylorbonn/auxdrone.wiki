25.0315 [Doc URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-doc-deployments) [Stack URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Stack-deployments) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), [Git](https://github.com/terrytaylorbonn?tab=repositories)

<br>

This is my first demo of AI chat integrated into a frontend. The "stack" is actually
- #322 Ollama Mistral LLM backend (running on my local PC)
- #266 React frontend (deployed on Render)

Note: This demo does not include RAG (thats the next goal).

Sections below
- 1 "Master" diagram (with parts from this demo in red boxes)
- 2 Diagram of this demo (4.5 RAG TODO)
- 3 POST prompt example (I will probably not keep this running all the time on my local PC)

<br><br> 

# 1 Master diagram (with this demo in red boxes)

This "master" diagram gives a complete overview of the functionality I want to demo in the demo stacks. The red boxes highlight those functions demo'd in this "stack" 8. 

![image](https://github.com/user-attachments/assets/34be7841-7fea-487f-9d86-37b518aca5e8)


<br><br> 

# 2 This demo (4.5 RAG TODO)

A simplified diagram of only what is demo'd in this stack 8.

![image](https://github.com/user-attachments/assets/902265db-01b5-4fec-9d5e-b5d909ed371c)

<br><br> 

# 3 POST prompt example


This is the basic workflow:
- 3.1 FE. Enter a prompt (asking something about the target product; the data is from the product docs which was added to the model using RAG (adding RAG content is the next demo I will be working on; this demo merely uses a model that I downloaded)).
- 3.2 BE
- 3.3 Ngrok

<br> 

## 3.1 FE

<br> 

![image](https://github.com/user-attachments/assets/e9d34942-a144-436b-b6c1-78a092b5b629)


<br> 

## 3.2 BE

![image](https://github.com/user-attachments/assets/7038d72e-8a63-4321-b518-89ab5127c04b)

<br> 

## 3.3 Ngrok

![image](https://github.com/user-attachments/assets/055cf731-bd52-4576-b1f2-b50bccffb15e)

![image](https://github.com/user-attachments/assets/802f37b5-dfe2-4abf-a080-b18aae63e864)








