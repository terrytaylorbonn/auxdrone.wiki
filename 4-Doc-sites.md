25.0222 (0208) [Doc URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-doc-deployments) [Stack URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Stack-deployments) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), [Git](https://github.com/terrytaylorbonn?tab=repositories)

# 4 Non-stack doc/API/AI
----------

Create the non-MERN docs
- [4.1a Sites](https://github.com/terrytaylorbonn/auxdrone/wiki/1-Sites-and-docs)
- [4.1b Docs](https://github.com/terrytaylorbonn/auxdrone/wiki/1b-Docs)
- [4.2 Postman / API docs](https://github.com/terrytaylorbonn/auxdrone/wiki/2-Postman-docs)
- [4.3 AI-gen doc content](https://github.com/terrytaylorbonn/auxdrone/wiki/3-AI-gen-doc-content)
- [4.4 AI chat (local/remote model)](https://github.com/terrytaylorbonn/auxdrone/wiki/4-AI-chat)
- [4.5 RAG](https://github.com/terrytaylorbonn/auxdrone/wiki/3-ChatMAQ)
  - [4.5b RAG notes/diagrams](https://github.com/terrytaylorbonn/auxdrone/wiki/4.5b-RAG-notes-diagrams)
- [4.6 Etc (routers, vectorDB)](https://github.com/terrytaylorbonn/auxdrone/wiki/0.4-Vector-DB) 25.0218
- [(4.7 Notes)](https://github.com/terrytaylorbonn/auxdrone/wiki/4.5-Notes-AI)


![image](https://github.com/user-attachments/assets/6845d384-94a3-436d-b5a1-fd02e14c71b2)



<!--
  - [4.1 Sites + docs](1-Sites-and-docs)
  - [4.2 Postman](2-Postman-docs)
  - [4.3 AI-gen doc content](3-AI-gen-doc-content)
  - [4.4 AI chat (local/remote model)](4-AI-chat)
  - [*(4.5 Notes)*](4.5-Notes-AI)
-->





<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br><br>
<br>
<br>
<br>
<br><br>
<br>
<br>
<br>
<br>
<br>
<br>

-------------------------------------


# Phase #2 Doc org/content

This where the tech writer, product owner, marketing etc write the text/diagrams. 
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




Use AI to 
- 1 create scaffolding for 
  - QS
  - GS
  - dev website
  - concepts
  -main webpage
- 2 create the content
  - search / scrape anything possible
    - from the [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) docx's
    - from github code (let AI describe it)
  - ask AI to create org, concepts, etc (just for initial version)
- 3 redo the content
  - reorg
  - write the final intro/concepts material


-------------------------------------



25.0222 (0214 reorg) [(Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

# Non-stack doc deployments

<br>

- [1 API/API-doc ecosystem (Copilot)](1-Dev-concepts). Use AI (Copilot) wherever possible.   
  - Build MERN
  - Add API
  - Build API docs scaffolding (with AI?)
  - Build text doc sites scaffolding (with AI?)
- [Phase #2 docs](2-Doc-org-content). 
  - AI-create docs.
  - Use LLM reasoning to search public and scrape* private text sources.
  - Text/diagrams written by the tech writer, product owner, marketing manager, etc (wiki, Gdrive, API test, web site text). 
- [Phase #3 chatbot](3-ChatMAQ). 
  - Copilot-style chat bot using LLM/RAG.
  - Scraped* from phase #2 docs.

<br>

\* "scrape" = use AI tools to crawl over info sources (planning docs, docx's, lab notes) to collect info.

About using AI: If you automate too much of dev and writing with AI, then you might end up like someone with an AI driven (battery powered) car:
  - You have no control over whats under the hood.
  - Only a real expert can fix anything.
  - The AI may fail (and leave you stranded or worse).

I want to use only as much AI as currently is reasonable (with eyes on the future).



<br>

![image](https://github.com/user-attachments/assets/33386998-8b32-4e79-b3bb-9fd598959356)

<br>

![image](https://github.com/user-attachments/assets/fa4e994b-943f-4a81-b91c-a44d20c020c1)



<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

-------------------------------------
# NOTES / TODO

## My approach to creating docs and tutorials

from https://github.com/terrytaylorbonn/auxdrone/wiki/Docs-tutorials

<br> 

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

<br>

-----



## CREATING (REPLICATING) / DOCUMENTING DEMOS

(need to update this section)

<!--
<br>

### How traditional videos teach API sandbox topics 

 ![image](https://github.com/user-attachments/assets/eb9efc24-da1d-442c-b2eb-5c730644f21b) 

I recently completed a demo for a 8 hour video series for a MERN stack. The deployment was during the last half hour. The problems with this approach 
- No real-world projects are done that way. You get a minimal skeleton running and test deploy. Then add functionality and redeploy many times.
- Students want to see the final code works before investing a week into doing the video (outdated videos result in problems that are difficult to solve). 

How I did the 8 hour video 
- Watched the video at 2x playback speed while noting any config commands.
- Took the final GIT and got it running and deployed. 
- Then started drilling down into the details.

<br>

### My approach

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








<!-- 
### 5 Student creates own wiki / gdrive / portfolio site 

Always save your work, always have a plan. Lose nothing. Be able to go back to anything done in the past. Focus, focus, focus.

### 6 Focus on real-world productivity

Learn how to  
- Work independently (that means fluency with the latest iteration of code complete and search ("AI") tools).
- Get that first job. 

The best approach is top-down learning.
- First high level (deployments, CI/CD, GIT, APIs, Postman, VSC, etc etc)
- Teach the low-level piecemeal, as it is encountered/required.

In other words, on day 1 start a demo focusing on the minimum required to make a minimal MERN deployment, not on "what is a tuple". 
-->



<br><br><br>

--------------

# Notes2

I'd reinterpret some common concepts. For example: An detailed explanation (draft) of an MVC implementation example that explains the confusing terminology (see #901 for details). 

![image](https://github.com/user-attachments/assets/5dbac386-1ef4-4a30-ac4b-c95310e30fc2)


Backend Developer Roadmap 2025: The Complete Guide [Hayk Simonyan](https://www.youtube.com/@hayk.simonyan)
https://www.youtube.com/watch?v=I-dwsMkIYDo

![image](https://github.com/user-attachments/assets/ec7bdbb3-662a-48ee-a78f-76cc46607063)

Session Vs JWT: The Differences You May Not Know!

[ByteByteGo](https://www.youtube.com/@ByteByteGo)

20 System Design Concepts Explained in 10 Minutes

https://www.youtube.com/watch?v=i53Gi_K3o7I

[NeetCode](https://www.youtube.com/@NeetCode)


https://www.youtube.com/watch?v=fyTxwIa-1U0

systems design

https://www.youtube.com/watch?v=F2FmTdLtb_4


Top 6 Most Popular API Architecture Styles [ByteByteGo](https://www.youtube.com/@ByteByteGo)
https://www.youtube.com/watch?v=4vLxWqE94l4

Front-end web development is changing, quickly [Fireship](https://www.youtube.com/@Fireship)
https://www.youtube.com/watch?v=TBIjgBVFjVI

<!-- 
I would teach all of this in a unique way that I have not seen anywhere else. Some aspects:
- DO the most basic examples, then explain the concepts, how it fits into big picture.
- list good videos that already exist... dont try to reinvent the wheel.
  - one of the most difficult parts for a newbie is finding the best video demos (that are not outdated)
- list my .docx's that that are updated... videos get outdated and not renewed.. thats why i like the docxs
-->