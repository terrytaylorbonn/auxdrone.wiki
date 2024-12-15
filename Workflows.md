24.1215 v1 (WIP) [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

This page (WIP) attempts to summarize the major workflows.

<br>

<!--  I try to use AI (Copilot, GPT (ChatGPT)) whenever possible. AI has no real intelligence, but what it does have drastically raises productivity. They give amazingly accurate and useful simple direct instructions on how to get things done.  Copilot and GPT are the latest generation of such tools. And they are impressive. They give you what software companies seemingly cant bring themselves to give you: They help you avoid the (Alice in Wonderland style) "rabbit holes" when trying to spin something up. And the latest SaaS/PaaS offerings also simplify dev. -->

# Typical workflow for non-AWS/GCP

The following diagram sums up the general workflow:
- 1 (2.1) Create a (Hugo, Jekyll, ..) starter (on Vercel, Netlify..) 
- 2,3 Copy to my GitHub and local repo
- 4,5 (1.2) Add API/DB + (1.3,1.4) Swagger code 
- 6,7 (2.1) Deploy again

<br>

![image](https://github.com/user-attachments/assets/e6a4c99e-88b7-4529-8202-ce442b173f2c)



![image](https://github.com/user-attachments/assets/d1b7652b-3d92-4d93-93c1-ea53262ed3e9)

<br>

## My best attempt yet to complete such a workflow


A recently sandbox demo is a great example. #252_(OK)_angular_bplate_VERCEL_v01_24.1214.docx ([Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)) is deployed at https://angular-boilerplate-omega-two.vercel.app/.

The local version of this (on my PC) has 

1 Angular at :4200 

![image](https://github.com/user-attachments/assets/21afed4f-d237-49ce-8759-1c94b85b6027)

2a Local Postgres DB

![image](https://github.com/user-attachments/assets/727af136-0220-4dc7-bf74-265d9341922f)

2b Later switched to Neon Postgres DB

![image](https://github.com/user-attachments/assets/36b9cfec-5b9d-4caa-ba99-4e94f26cb5aa)

3 Local swagger that gets data from DB 

![image](https://github.com/user-attachments/assets/1406a9d3-7543-4137-8095-41ae3641706d)

I am still learning what it takes to get this all working on the Vercel deployment (never worked with Angular before). Will take some time.

