25.0512 (0418) [Doc URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-doc-deployments) [Stack URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Stack-deployments) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)



# A0 AI stack concepts 


<br>

An "AI stack" primarily means an 
- LLM (ChatGPT, Gemini, etc). The source of the AI. 
- Agent (such as a chat within a browser). Allows you to interact (easily) with the LLM.  
- External add-on functionality (such as RAG/Tools/MCP).



<br>

## My version of the Karpathy "deep dive" (P1-P4)


See [#498b_ai_deep_dive_KARPATHY_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) for details (the docx is a very draft WIP).


Following diagram summarizes the  
- P1 Base model: The main token generator (takes input tokenized text and outputs single tokens)
- P2 LLM model: Patch or “wrapper” around P1 that enables easier communication.
- P3 Agent: Binary program (python) that drives script/human interaction.
- P4 External: Various resources at disposal of agent.
 
![image](https://github.com/user-attachments/assets/62d5cf32-7bbb-46d2-843e-7795a074960f)

<br>


## My personal take on "AI"


1 The AI stack half of the sandbox is all about showing how to use basic AI tools to solve problems. More of a practical approach (no hype) rather than visionary (hype). 
- [Linus Torvaldis prefers to fix potholes to being a visionary](https://www.youtube.com/shorts/I-YL0BeWZyU)

2 AI means binary machines doing incredible things (like the [TI SR50](https://en.wikipedia.org/wiki/TI_SR-50) calculator when I was a kid), freeing real (human) intelligence to do far more interesting and important things. That means more jobs, not less:
- [Strategies to Thrive as AIs get Better - Especially for programmers / Option 4](https://youtu.be/A_fOHpBqj50?t=658). @13:00 "I've talked on this channel a lot about how I don't think that AI  can replace programmers....  I think that in the long term we're going to end up with more software jobs, not less...". @15:55 he talks about "[going wide](https://youtu.be/A_fOHpBqj50?t=955)" ... thats what this site is about.

3 AI is a lot of hype


3.1 I studied the answer sheet for my Chinese drivers license test. I internalized the answer sheet. That’s what an LLM base model does. Its “trained” (weights) on the answers, and can then answer the questions. That’s “AI”.

3.2 AI simple selecs the most probable answer. Even if its garbage. There's a marketing term for this: "Hallucinations".

3.3 The LLM dev community is constantly exaggerating AI. And most users don't understand the tech, so the devs are trusted. Reminds me of the blockchain industry.

3.4 Its not fully understood how AI works.

https://www.anthropic.com/research/a-mathematical-framework-for-transformer-circuits 

 
![image](https://github.com/user-attachments/assets/d169ba25-ccce-4906-b20b-7b9b41ec63ac)

3.4 The future? LCM/SONAR [youtu.be/Le86PMGK2Uk?t=384](https://youtu.be/Le86PMGK2Uk?t=384)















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