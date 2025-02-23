25.0223

# 4.1b Docs




25.0208 [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

# Docs/tutorials (for LLM)

<br> 

My approach to creating docs and tutorials.
- No AI (requires real intelligence).
- First create lab notes (docx's in [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)) during hands-on exploration of topics.
- After organization and content have stabilized (requires time): 
  - Convert the lab notes into user docs (docx's).
  - Publish docx user docs as webcontent.
  - **Train the LLM on the docx, swagger, UI, etc content** (see [5 AI LLM (TODO)](https://github.com/terrytaylorbonn/auxdrone/wiki/AI-LLM)).

<br> 


My tutorial style: 
- Start with Youtube video, templates (from Vercel, etc), or simple GPT/Copilot
- GIT code backups
- The goal of lab notes is enabling to reproduce later
- Eventually mix the content of docx's (future)
- Top down approach to creating demo content (see "CREATING (REPLICATING) / DOCUMENTING DEMOS" below). 
  - First deploy a minimal viable app.
  - Then fill out the app in stages (deploy often to verify).
  - Use AI wherever possible.

<br><br><br>

-----



# CREATING (REPLICATING) / DOCUMENTING DEMOS

(need to update this section)

<!--
<br>

## How traditional videos teach API sandbox topics 

 ![image](https://github.com/user-attachments/assets/eb9efc24-da1d-442c-b2eb-5c730644f21b) 

I recently completed a demo for a 8 hour video series for a MERN stack. The deployment was during the last half hour. The problems with this approach 
- No real-world projects are done that way. You get a minimal skeleton running and test deploy. Then add functionality and redeploy many times.
- Students want to see the final code works before investing a week into doing the video (outdated videos result in problems that are difficult to solve). 

How I did the 8 hour video 
- Watched the video at 2x playback speed while noting any config commands.
- Took the final GIT and got it running and deployed. 
- Then started drilling down into the details.

<br>

## My approach

------------------------------------------     -->

  - Docx files in the [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) (these are for now basically my lab notes)
  - [Git repos](https://github.com/terrytaylorbonn?tab=repositories)



The following summarizes the API sandbox approach to documentation.

#### 1 Updated [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) docx's as the source of truth

Youtube videos do not get updated. You need the details, updated regularly, in print. In this wiki the docs are currently Gdrive docx's that are my lab notes (that could be used to create end user docs).


#### 2 GIT code for each chapter

- Copy and paste (where appropriate), not endless (error prone) typing. 
- Explain code without typing it out.
- Comment out code that is temporarily not needed.

#### 3 Code deployed in stages

First deploy the minimal functional code (stage1):
- Deploy frontend React to Render 1
- Deploy backend Node/Express to Render 2
- Setup MongoDB

![image](https://github.com/user-attachments/assets/84fd547c-75b3-429e-b67f-ecf3c17ea5eb)

Then deploy for stage 2, 3, until finished.

#### 4 "Drill down" into the code

Understand the top level, then drill down into the lower levels for the backend (in this example from [#901](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) Express, Node, and Mongo)... 

![image](https://github.com/user-attachments/assets/c957e6e1-9c39-443a-b3ef-0aced79b9ed1)

... and the frontend (React).

![image](https://github.com/user-attachments/assets/5307771d-7df7-48f9-9e8e-84aaf4d32c38)

#### 5 Use AI wherever possible


#### 6 Intro the ecosystem and Youtube authors/videos









<br> 
<br> 

------------------------