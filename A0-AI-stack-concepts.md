25.0526 (0512,0418) [Doc URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-doc-deployments) [Stack URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Stack-deployments) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)

## The AI sandbox is all about learning what is required to exploit future opportunities:

https://www.youtube.com/watch?v=KrRD7r7y7NY 
 
![image](https://github.com/user-attachments/assets/316a08dc-acb0-45ed-8123-a17465111384)

## DEMO. ANALYZE. DOCUMENT. REPEAT

## 3 steps of progression 

- A1 [AI stack demos](https://github.com/terrytaylorbonn/auxdrone/wiki/A1-AI-stack-demos). Hands-on experience.
- A1b [AI stack deployments](https://github.com/terrytaylorbonn/auxdrone/wiki/A1b-AI-stack-deployments). Create deployments.
- A2 [AI stack docs](https://github.com/terrytaylorbonn/auxdrone/wiki/A2-AI-stack-docs). How will all this be documented?




<br/>


I started out building AI drones, then Tech stacks, and then the core focus settled on the topic of this section: AI stacks (LLM models, agents, tools, etc).

I am building this section as a logical organized framework that in the future I can
- understand and organize topics
- approach more in depth topics efficiently … exploration in a more methodical way to make sure I hae covered all the bases
- keep abreast of the latest changes… this is a living document

The challenge is that I have been learning from demos. Demos I found thanks in great part to youtube search algorithms, great demos, Anything I could get to run, with just me, Copilot and ChatGPT. But youtube authors do not usually organize things much conceptually.. so I’m guessing about how to org.

After a several months, its now time to inventory it all, make sense of it. rehash it. That’s a process I go thru often in projects I’ve worked on before, but in customer projects  I have system experts to help and guide, feedback. things go quicker than this.

In any case, its an iterative process. in this iteration, the following is the structure that reflects my understanding. its prioritized by increasing (security) risks.


<br/>

#### A1-0 Demos full quick

Full demos (usually going quickly through an API).

#### A1-1 Very low level demos 
to learn the core stuff about weights, models, etc.. its missing the glue logic and size, both important for real world models.

![image](https://github.com/user-attachments/assets/138eb3cb-067b-416e-bba7-fba114b60a2e)

#### A1-2 Deploy and fine tune real world models (download them).

![image](https://github.com/user-attachments/assets/8f088f8e-42a8-4e4b-be99-957131e331fb)

#### A1-3 Agents (any code that calls LLM api) running locally.

![image](https://github.com/user-attachments/assets/a4e9597c-1cc4-4214-bd57-de06046a3434)

#### A1-4 Tools local. No security risks since the token, etc stay local.

![image](https://github.com/user-attachments/assets/2b1e7ba2-fa73-404c-92b8-076bd4ef042d)

#### A1-5 Deploy agent. RISKS: tokens deployed. Calls remote model.

![image](https://github.com/user-attachments/assets/0ada7380-7bd1-4d59-ac72-ede3be0c2fa7)

#### A1-6 Deploy model. Model can now be hijacked? 

![image](https://github.com/user-attachments/assets/868bc46b-477c-446c-afdc-cad8dcbdb80d)

#### A1-7 MCP.  Tokens at risk

![image](https://github.com/user-attachments/assets/9bc7e7dd-db07-41d2-a9cb-a9dda5b2852a)

#### A1-8 A2A trusting other agents, vendor lockin (Google).

![image](https://github.com/user-attachments/assets/bd472f1b-046d-453c-8a24-0a922f2ebaf8)


<br/>


----------------------
----------------------
----------------------

<br/>

# Stack concepts

D0 (tech) [Stack concepts](https://github.com/terrytaylorbonn/auxdrone/wiki/Stack-concepts) is pretty simple (I stuck to MERN). But the AI stack gets a lot more complex. 

Basic ideas of this section:
- LLM = brains
- Agents bring the deterministic workflow control
- Agents are many types and complex
  - usually only change API call to connect to model (model is just the "brains"?)
- UI is not so important, but put it in here because it will usually connect to agent
- RAG, tools, MCP, etc: Connection to the "real world" of digital tools
  - agent is probably tightly designed for the RAG, tools, ets
- A2A to other agents 



An "AI stack" primarily means (these were separate wiki pages... just add them (just diagrams) to this page sometime)
- SECURITY??
- [LLMs (concepts)](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-concepts)
- [Agents](https://github.com/terrytaylorbonn/auxdrone/wiki/A0.2-Agents)
- [Agent-LLM connect](https://github.com/terrytaylorbonn/auxdrone/wiki/A0.2b-Agent-LLM-connection)
- [UI (Gradio, Streamlit)](https://github.com/terrytaylorbonn/auxdrone/wiki/A0.1-UI)
- [Agent addons (RAG, MCP, etc)](https://github.com/terrytaylorbonn/auxdrone/wiki/A0.2c-Agent-addons)

<br/>

# Conceptual comparison: Tech stack (MERN) <> AI stack


MERN (left) and AI stack (right) (with Postman in the midddle).
- level 1 
  - (left) React is the UI and workflow. Usually uses EN API, but can also implement the API itself and directly connect to DB.
  - (right) A0.1 [UI (Gradio, Streamlit)](https://github.com/terrytaylorbonn/auxdrone/wiki/A0.1-UI). Can directly connect to the model wrapper. 
- level 2 Workflows 
  - (left) EN usually has the API for access to the DB.
  - (right) A0.2 [Agents](https://github.com/terrytaylorbonn/auxdrone/wiki/A0.2-Agents). Agent usually runs the workflows.
- level 2b A0.2b [Agent-LLM connect](https://github.com/terrytaylorbonn/auxdrone/wiki/A0.2b-Agent-LLM-connection)
- level 3 DB/Model 
  - (left) DB.
  - (right) A0.3 [LLMs](https://github.com/terrytaylorbonn/auxdrone/wiki/LLMs). The base model (token generator) and the "wrapper" (all the logic that surrounds the base).

This is just my initial attempt at organizing the concepts.

![image](https://github.com/user-attachments/assets/818ecc68-eb93-4258-b418-115e477c2de0)

<br/>


## My version of the Karpathy "deep dive" (P1-P4) CONCEPTS


See [#498b_ai_deep_dive_KARPATHY_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) for details (the docx is a very draft WIP).


Following diagram (some details may be wrong; still working on this) summarizes the  
- P1 Base model: The main token generator (takes input tokenized text and outputs single tokens)
- P2 LLM model: Patch or “wrapper” around P1 that enables easier communication.
- P3 Agent: Binary program (python) that drives script/human interaction.
- P4 External: Various resources at disposal of agent.
 
![image](https://github.com/user-attachments/assets/8ff5bf5a-c2df-400a-8165-bbd398957650)









<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>


------------------

# OLD

## Core concepts
- "1 AI stack diagram" below show core AI stack concepts.
- "2 MERN stack diagram" shows corresponding MERN stack concepts (comparing with MERN is my original idea, not sure it makes sense).
- "3 docx #499" shows the table of demo docx's in my #499 planning doc.

Note:
- MERN demos were complete; AI stack demos are not. all piecemeal. It will take a while to create a complete demo.
- AI stack demos do not include deployment. I need to figure this out.

<br/>

## 1 AI stack diagram (add LangSmith, LangFuse)

![image](https://github.com/user-attachments/assets/55bd0807-c960-4280-a527-2e36e76beb98)

<br/>

### 2 MERN stack diagram (for comparison)

![image](https://github.com/user-attachments/assets/fb1a43e1-5316-49f0-8aaa-752904d512f6)

<br/>

## 3 docx #499 (mostly Youtube) demo tables

[#499_AI_API_deployments_devplan_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) has a table that shows all the demo docx's and what parts they include.

<br/>

![image](https://github.com/user-attachments/assets/125d8513-59d6-43cc-8ed6-e3e74592aa90)




<br><br><br><br><br><br><br><br><br><br><br><br>


------------------

<br>

## 25.0408 OLD

I am trying to make the AI sections (A1-4) a conceptual mirror of the stack (S1-4) sections.

commments
- Maybe I am making this too complex, and i am an beginner with the AI stuff, but I instinctively try to find the parallels between MERN and AI.
- Seems to me that this concept is totally missing from the AI world.
- In general what makes the AI so confusing for me is this top level missing concepts.

Then again maybe i am running around in circles.. if so, this will become apparent.

Note
- For stacks, 
  - S1 the biggest part of the demos was building the stack. 
  - S2 the routing/state was setup while building stack.
  - S3 REST APIs were also built in demos while building stack
- but For AI, 
  - A1 you dont build the model (too complex).
  - A2 chat/workflows are done separately
  - A3 as are RAG/tools/MCP (getting outside data)

NOTE FOR S1 below:
- i see the model as just a DB with some added AI functionality (like mongo).
- The AI agent manages the workflows (as does React). 



![image](https://github.com/user-attachments/assets/b3576dca-1abc-452e-99f3-596472a82c63)