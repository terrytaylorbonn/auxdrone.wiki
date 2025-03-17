25.0316 [Doc URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-doc-deployments) [Stack URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Stack-deployments) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), [Git](https://github.com/terrytaylorbonn?tab=repositories)

# FE 8 266

<br>

This is #266 React frontend (deployed on Render).

![image](https://github.com/user-attachments/assets/234a8b03-9332-4fed-8e19-440fb8b00d57)

<br>

# BE integrations


## 1 #322 

For details see BE [BE 322 Uvicorn AI‐chat‐Mistral (LHost)](https://github.com/terrytaylorbonn/auxdrone/wiki/BE-322-Uvicorn-AI%E2%80%90chat%E2%80%90Mistral-(LHost)).

[Mistral-322-(NO-RAG)](https://github.com/terrytaylorbonn/auxdrone/wiki/Mistral-322-(NO-RAG)).


![image](https://github.com/user-attachments/assets/cf6b4d6c-47da-4e65-973c-ef1bf98cc296)



















<!-- --------------------------------------------

This is my first demo of AI chat integrated into a frontend. 

- 

<br>

TOC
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
- 3.1 FE (3). On the frontend enter a prompt (asking something about the target product; the data is from the product docs which was added to the model using RAG (adding RAG content is the next demo I will be working on; this demo merely uses a model that I downloaded)).
- 3.2 Ngrok. The request goes through Ngrok to the backend running on my personal PC (this is usually turned off, so wont work if you try).
- 3.3 AI model (Mistral) (4.4). Running 100% on my PC (not fast, but free). Formulates the response. In a future setup I want to customize the model content (with RAG) to cover topics specific to the documented product..
- 3.4 BE (1). The backend sends the prompt to the AI model.

The response is then sent back to the FE. 

<br> 







# Backend integrations

## #322 Ollama Mistral LLM backend (running on my local PC)

https://github.com/terrytaylorbonn/auxdrone/wiki/Mistral-322-(NO-RAG)


## 3.1 FE (3)

<br> 

![image](https://github.com/user-attachments/assets/e9d34942-a144-436b-b6c1-78a092b5b629)

### Note: Posting with Postman

![image](https://github.com/user-attachments/assets/cbdf076d-6d2c-423b-8ef9-9f994fe47e83)




<br> 

## 3.2 Ngrok

![image](https://github.com/user-attachments/assets/055cf731-bd52-4576-b1f2-b50bccffb15e)

![image](https://github.com/user-attachments/assets/802f37b5-dfe2-4abf-a080-b18aae63e864)

<br> 

## 3.3 AI model (Mistral) (4.4)

See #322 for details.

Installing Ollama in WSL (Windows Linux).

![image](https://github.com/user-attachments/assets/fe06abc5-8fa5-4e96-88a1-f811cceb177f)

Ollama pull Mistral.

![image](https://github.com/user-attachments/assets/b5beaade-9aef-4647-a84e-be1d5864ec24)


## 3.4 BE (1)

Simple python program that calls the Mistral API.


![image](https://github.com/user-attachments/assets/72483601-8a13-424c-8ba2-654f3aece88c)

![image](https://github.com/user-attachments/assets/7038d72e-8a63-4321-b518-89ab5127c04b)

<br> 


-->





