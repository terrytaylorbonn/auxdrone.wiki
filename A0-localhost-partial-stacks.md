25.0511 (0512,0418) [Doc URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-doc-deployments) [Stack URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Stack-deployments) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)

watsonx

# A0 AI stack concepts 




<br>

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

<br>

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

<br>


## My version of the Karpathy "deep dive" (P1-P4) CONCEPTS


See [#498b_ai_deep_dive_KARPATHY_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) for details (the docx is a very draft WIP).


Following diagram (some details may be wrong; still working on this) summarizes the  
- P1 Base model: The main token generator (takes input tokenized text and outputs single tokens)
- P2 LLM model: Patch or “wrapper” around P1 that enables easier communication.
- P3 Agent: Binary program (python) that drives script/human interaction.
- P4 External: Various resources at disposal of agent.
 
![image](https://github.com/user-attachments/assets/8ff5bf5a-c2df-400a-8165-bbd398957650)



# My personal take on "AI"


## AI is incredible 

AI means binary machines doing incredible things (like the [TI SR50](https://en.wikipedia.org/wiki/TI_SR-50) calculator when I was a kid), freeing real (human) intelligence to do far more interesting and important things. That means more jobs, not less:
- [Strategies to Thrive as AIs get Better - Especially for programmers / Option 4](https://youtu.be/A_fOHpBqj50?t=658). @13:00 "I've talked on this channel a lot about how I don't think that AI  can replace programmers....  I think that in the long term we're going to end up with more software jobs, not less...". @15:55 he talks about "[going wide](https://youtu.be/A_fOHpBqj50?t=955)" ... thats what this site is about.

## AI is a lot of hype
- I studied the answer sheet for my Chinese drivers license test. I internalized the answer sheet. That’s what an LLM base model does. Its “trained” (weights) on the answers, and can then answer the questions. That’s “AI”.
- AI simply selects the most probable answer. Even if its garbage. There's a marketing term for this: "Hallucinations".
- The LLM dev community is constantly exaggerating AI. And most users don't understand the tech, so the devs are trusted. Reminds me of the blockchain industry.
- Its not fully understood how AI works.

https://www.anthropic.com/research/a-mathematical-framework-for-transformer-circuits 

 
![image](https://github.com/user-attachments/assets/d169ba25-ccce-4906-b20b-7b9b41ec63ac)

## LCM/SONAR: The future of AI?  

[youtu.be/Le86PMGK2Uk?t=384](https://youtu.be/Le86PMGK2Uk?t=384)

![image](https://github.com/user-attachments/assets/38e23578-d331-42d1-985b-d3fc79a0cf4b)


## [How NOT to study AI](https://github.com/terrytaylorbonn/auxdrone/wiki/How-NOT-to-study-AI)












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

<br>

## 1 AI stack diagram (add LangSmith, LangFuse)

![image](https://github.com/user-attachments/assets/55bd0807-c960-4280-a527-2e36e76beb98)

<br>

### 2 MERN stack diagram (for comparison)

![image](https://github.com/user-attachments/assets/fb1a43e1-5316-49f0-8aaa-752904d512f6)

<br>

## 3 docx #499 (mostly Youtube) demo tables

[#499_AI_API_deployments_devplan_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) has a table that shows all the demo docx's and what parts they include.

<br>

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