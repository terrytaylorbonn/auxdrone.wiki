25.0214 [(Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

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

<br> 

# Generate docs with AI (LLM reasoning)

Use LLM "reasoning" (on the right in diagram below) to research/collect/create initial doc content.


**See docx's [#314](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) and [#315](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) for my (failed) attempts 25.0213 to get demos for this to work (missing details).**





Note: I am currently investigating how to use AI (RAG/LLMs) to "scrape" text from wiki/docx's to auto-create the above text (wherever possible). This tech is new and a challenge to get working :) , but is really promising.

![image](https://github.com/user-attachments/assets/b3f4ead4-9bb1-4cf5-af54-b80a348e29a8)

<br> 
<br>

-----------------------------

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

# PROVONIX 

25.0206 [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

If you cant beat 'em, join 'em. Rather than building your own from scratch, use something like Provonix (HUNGARY / DRUPAL).

Well, probably not a good idea. Unless you are OK with lockin.  https://www.drupal.org/forum/support/converting-to-drupal/2023-12-14/sadly-it-is-goodbye-drupal-for-me. Sounds like a Drupal-based system means lock-in (to Provonix).

In any case, I include Drupal for the great example sites they have. As inspiration. 

<br>


----------

<br>


https://devportals.pronovix.com/api-catalog

Pronovix builds custom-fit developer platforms in Drupal, a proven enterprise-ready technology with a large consultant and developer community.




![image](https://github.com/user-attachments/assets/56a157e2-8d2a-42e3-a976-b845d96be4ae)

![image](https://github.com/user-attachments/assets/04f8574a-2f3b-4555-93cc-6e3f32f38216)

![image](https://github.com/user-attachments/assets/942bd979-b114-4f7c-84df-70b414bc3d24)

![image](https://github.com/user-attachments/assets/ddf287cc-3908-4ce7-8a35-01aeeb9ef2ce)

![image](https://github.com/user-attachments/assets/53e2e091-fb4e-4bbd-be8e-859a4ee212fe)



