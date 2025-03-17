25.0317 [Doc URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-doc-deployments) [Stack URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Stack-deployments) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), [Git](https://github.com/terrytaylorbonn?tab=repositories)

# BE #322 BE-Uvicorn / AI-chat-Mistral (LHost)

<br>

This BE [#322](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) demos local model (NO RAG).

Note: 
- This demo does not include RAG (thats the next goal).
  - **Something like demo'd in [RAG #311](https://github.com/terrytaylorbonn/auxdrone/wiki/RAG-311) (had a very big delay, but ran all locally)**
- Or: For production you might instead spend the money to custom train a model for the product?

<br>

# FE integrations


## 1 FE [#266](https://github.com/terrytaylorbonn/auxdrone/wiki/Stack-8-266) React

![image](https://github.com/user-attachments/assets/0f01aba5-d2c6-41ac-95bd-09d65f15dfe3)


<!--
![image](https://github.com/user-attachments/assets/e6026e97-ec6f-454f-802a-b5aa745c1e49)
![image](https://github.com/user-attachments/assets/74e1c254-916e-4893-b43a-d33b69e8914a)
-->


This is the basic workflow:
- 1.1 FE (3). On the frontend enter a prompt (asking something about the target product; the data is from the product docs which was added to the model using RAG (adding RAG content is the next demo I will be working on; this demo merely uses a model that I downloaded)).
- 1.2 Ngrok. The request goes through Ngrok to the backend running on my personal PC (this is usually turned off, so wont work if you try).
- 1.3 AI model (Mistral) (4.4). Running 100% on my PC (not fast, but free). Formulates the response. In a future setup I want to customize the model content (with RAG) to cover topics specific to the documented product..
- 1.4 BE (1). The backend sends the prompt to the AI model.

The response is then sent back to the FE. 

<br> 

### 1.1 FE (3)

<br> 

![image](https://github.com/user-attachments/assets/e9d34942-a144-436b-b6c1-78a092b5b629)

### Note: Posting with Postman

![image](https://github.com/user-attachments/assets/cbdf076d-6d2c-423b-8ef9-9f994fe47e83)




<br> 

### 1.2 Ngrok

![image](https://github.com/user-attachments/assets/055cf731-bd52-4576-b1f2-b50bccffb15e)

![image](https://github.com/user-attachments/assets/802f37b5-dfe2-4abf-a080-b18aae63e864)

<br> 

### 1.3 AI model (Mistral) (4.4)

See #322 for details.

Installing Ollama in WSL (Windows Linux).

![image](https://github.com/user-attachments/assets/fe06abc5-8fa5-4e96-88a1-f811cceb177f)

Ollama pull Mistral.

![image](https://github.com/user-attachments/assets/b5beaade-9aef-4647-a84e-be1d5864ec24)


### 1.4 BE (1)

Simple python program that calls the Mistral API.


![image](https://github.com/user-attachments/assets/72483601-8a13-424c-8ba2-654f3aece88c)

![image](https://github.com/user-attachments/assets/7038d72e-8a63-4321-b518-89ab5127c04b)

<br> 



