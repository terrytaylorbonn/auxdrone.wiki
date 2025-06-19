25.0608 (0526,0512,0418) [Doc URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-doc-deployments) [Stack URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Stack-deployments) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)

This part of the wiki has the following workflow:
1. Youtube demos from my favorite bloggers (listed in chapter "Sources (authors)" in docx [#499_ai_stack_demo_master_list_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)) to keep up with the latest.
1. Demo deployments (my focus is currently more on local models that run without an internet connection).
1. "Hackathons" or "GPT sprints" where I use only GPT (Copilot) to build AI stacks.
1. DEEP DIVE. Right now its kind of empty, but the idea is to deep dive (continuing from where the hackathons left off) into the 5 main areas shown in the diagram below.<br/>
![image](https://github.com/user-attachments/assets/57301728-4f93-4b30-a29d-d04ce2e8036b)
1. AI stack documentation.

<br/>



<br/>

# GOALS

<br/>

## 1 Winning the race for future opportunities

Or (in my case) just landing a good AI job. :)

This video from Andrew NG ("ing") sums up AI opportunities. 
https://www.youtube.com/watch?v=KrRD7r7y7NY 

<!-- This is his diagram from the video. In the next wiki page "[Concepts](https://github.com/terrytaylorbonn/auxdrone/wiki/Concepts_25.06)" I go into detail about how this diagram relates to wiki content. -->
 
![image](https://github.com/user-attachments/assets/316a08dc-acb0-45ed-8123-a17465111384)

<br/>

## 2 Youtube video: Become An Autodidact is The Most Important Skill

But how to go from watching a video to actually doing the tech? You need to learn yourself. And you can with AI copilots.

This genius is doing incredible things without assistance (in his modest Berlin apartment). He sums up it up perfectly.

https://www.youtube.com/watch?v=x4F-jRK8Hoc

![image](https://github.com/user-attachments/assets/a8bf46e4-edff-4279-a1d8-1a01e6a22a47)

<br/>

## 3 This site: My hacking history / your shortcut

but how to connect the youtube hacking chaos with Andrew's big picture? where is the structured approach?

I found none. so I had to hack things out, figure them out. And I created this Wiki to organize it all. I spent the past 6 months building AI stacks (before that I spent 3 months building tech stacks (MERN), then 9 months building AI drones). 

This wiki is now Your QS to taking the shortcut to navigating the AI jungle. see the next wiki page "[Concepts](https://github.com/terrytaylorbonn/auxdrone/wiki/Concepts_25.06)" for details.

![image](https://github.com/user-attachments/assets/d9ede118-88c9-4965-9865-5cfdcabcca5e)




<br/><br/><br/><br/><br/><br/><br/><br/>
<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>


----------------------


<br>

## 3 steps of progression 

- A1 [AI stack demos](https://github.com/terrytaylorbonn/auxdrone/wiki/A1-AI-stack-demos). Hands-on experience.
- A1b [AI stack deployments](https://github.com/terrytaylorbonn/auxdrone/wiki/A1b-AI-stack-deployments). Create deployments based on demos.
- A2 [AI stack docs](https://github.com/terrytaylorbonn/auxdrone/wiki/A2-AI-stack-docs). Generate end-user docs (not sure myself yet what kind of docs).



# 25.0528 OLD

I started out building AI drones, then Tech stacks, and then the core focus settled on the topic of this section: AI stacks (LLM models, agents, tools, etc).

I am building this section as a logical organized framework that in the future I can
- understand and organize topics
- approach more in depth topics efficiently … exploration in a more methodical way to make sure I hae covered all the bases
- keep abreast of the latest changes… this is a living document

The challenge is that I have been learning from demos. Demos I found thanks in great part to youtube search algorithms, great demos, Anything I could get to run, with just me, Copilot and ChatGPT. But youtube authors do not usually organize things much conceptually.. so I’m guessing about how to org.

After a several months, its now time to inventory it all, make sense of it. rehash it. That’s a process I go thru often in projects I’ve worked on before, but in customer projects  I have system experts to help and guide, feedback. things go quicker than this.

In any case, its an iterative process. in this iteration, the following is the structure that reflects my understanding. its prioritized by increasing (security) risks.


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