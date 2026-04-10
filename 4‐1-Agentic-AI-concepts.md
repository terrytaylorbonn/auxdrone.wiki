26.0410 [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)

<br> 

This page is a WIP (reorganized 26.0410).


<br>


### 1) What is an agent
An agent is:
- a loop
- that uses an LLM
- to decide actions
- on external tools/data
- under strict control

<br>

### 2) LLM limitations
LLM outputs are unpredictable
- outputs vary for same input 
- may break JSON / format 
- cannot be trusted directly in code 

<br>

### 3) Agent design constraints

Agents (typically Python scripts) are deterministic, and therefore must be designed carefully to work reliably with an LLM.

Because LLM outputs are unpredictable, agents must operate inside strict constraints:
- fixed actions
- JSON outputs
- validation
- deterministic execution

To achieve this, the agent focuses on:
- validation
- parsing
- output constraints
- structured data models (ontology / schema)

<img width="635" height="331" alt="image" src="https://github.com/user-attachments/assets/4cd33888-077f-4a7f-b4fb-b0c6692642a6" />


<img width="310" height="190" alt="image" src="https://github.com/user-attachments/assets/b6cd976d-d030-483d-a12d-7583a3f7e641" />  <br>

<img width="500" height="218" alt="image" src="https://github.com/user-attachments/assets/b8fd5ba0-13de-4093-8a55-550a0e7ad773" /> <br>

<img width="627" height="110" alt="image" src="https://github.com/user-attachments/assets/f6eaa4ca-0db2-4178-a976-635460cf00e8" /> <br>

<br>

### 4) Application design constraints

Even with controlled agent design, not all applications are suitable for agentic AI.

Agentic AI is best used for decision support and automation, not safety-critical control.

Agents are appropriate when:
- errors are low-cost
- outputs can be validated
- actions are reversible or supervised

Agents are NOT appropriate when:
- errors have high physical or safety consequences
- real-time guarantees are required
- full determinism is needed

For example, Safe operation of humanoid robots around people requires strict real-time control and safety guarantees that current LLM-based agents cannot provide.

<img width="366" height="160" alt="image" src="https://github.com/user-attachments/assets/039c61c2-bbfe-4dcc-a7de-d4ef8b493007" /> <br>


<br>

### 5) Standard agent loop 
This leads to the following standard agent loop.
All demos are variations of this loop, with different tools and constraints. 


1. User input (to the agent) (if there is a user)

2. Agent → LLM (plan request)
   message includes:
      - ANALYSIS SCHEMA TEXT
      - events_json (for PAL agent)

3. LLM → Agent
   returns structured plan

4. Agent validates plan <br>
   4b. if invalid → ask LLM to fix

5. Agent executes plan
   - deterministic code execution
   - may call Tools (Gmail/DB) if required

6. Tools → Agent
   return data

7. Agent → LLM (explain / finalize)
   sends results + context

8. LLM → Agent
   returns final response

9. Agent → User (if there is a user)

10. Loop back to step 1

The [first demo](https://github.com/terrytaylorbonn/auxdrone/wiki/4%E2%80%902-Agentic-AI-demos#11-first-basic-ai-app-demo-d4b) is the simplest demo that shows the core basics.

<img width="490" height="224" alt="image" src="https://github.com/user-attachments/assets/d260a7e2-aba6-461e-a76b-c8774dcd75d0" />



<br>

### 6) [Demos](https://github.com/terrytaylorbonn/auxdrone/wiki/4%E2%80%902-Agentic-AI-demos) 
These concepts are demonstrated in: <br>
[tie every concept directly to demos]
- AI app basics → output control
- PAL demos → planning + execution
- n8n demos → workflow automation

<br>

### 7) Substack posts

These are typically quick rough draft posts on various topics. A few examples:
- #72 [A simple AI app demo](https://ziptieai.substack.com/p/72-demo-a-simple-ai-app-agentic-ai). Deployed on Render.com.
- #68 [What is an AI platform?](https://ziptieai.substack.com/p/68-what-is-an-ai-platform) Basically a new iteration of the traditional app/POSIX/OS architecture.

<br>

### 8 Guru posts (mainly Youtube videos)

Recent videos (most are from my favorite AI blogger “Best Partner”) that are very relevant to my agent demos focus.
- 8.1 A VC analysis of the future agent market (it belongs to those who adapt quickly) (#375)
- 8.2 The future of AI belongs to framework tools that maximize AI model reliability (such as Harness) (#377)
- 8.3 An AI guru talks about the “bitter lesson” (bitter for AI gurus) of the unrealized promises of AI (#Welch)
- 8.4 An AI guru who has far more modest expectations (and no empty promises) for AI (#376)
 
#### 8.1 A VC analysis of the future agent market (it belongs to those who adapt quickly) (#375)

https://www.youtube.com/watch?v=mNhHjkf_ahM 【人工智能】Cursor要凉了么 | 顶级风投杰瑞·默多克警告过时 | 自主Agent | SaaS海啸主浪潮未至 | 编排层革命 | 软件买家剧变 | 基础设施重构 | AI原生公司 | 科技趋势

<img width="140" height="120" alt="image" src="https://github.com/user-attachments/assets/5499c5be-c16e-4949-b436-2bee2f50c520" />


<!-- <img width="700" height="420" alt="image" src="https://github.com/user-attachments/assets/686c9851-2462-4536-9fab-1576fe6a9c61" /> -->



#### 8.2 The future of AI belongs to framework tools that maximize AI model reliability (such as Harness) (#377)

【人工智能】Agent Harness Engineering | Agent驾驭/管控工程 | 长时任务的缺陷 | 计算机的操作系统 | 通用型和垂直型 | 苦涩的教训 | 工程实践
https://www.youtube.com/watch?v=qua6FfJmydo 
 

<img width="120" height="78" alt="image" src="https://github.com/user-attachments/assets/b6cd976d-d030-483d-a12d-7583a3f7e641" />


<img width="150" height="78" alt="image" src="https://github.com/user-attachments/assets/09607540-7d76-476a-bbaf-bcb96bd43975" />


#### 8.3 An AI guru talks about the “bitter lesson” (bitter for AI gurus) of the unrealized promises of AI (#Welch)

The following is a quote from Richard Sutton (AI guru) in the recent YT video “Can humans make AI any better?” (from Welch Labs https://youtu.be/2hcsmtkSzIw?t=547 ). This article states that it was a bitter lesson to discover that the “contents” of minds are so “irredeemably” complex (intelligent) that AI can not fake human intelligence.  

*Sutton's comments (I struggle to understand exactly what he is saying, but basically its sounds like "(1) AI is not intelligent. (2) The answer: Use the same AI tech to search and discover the world by itself)."*
 
<img width="600" height="233" alt="image" src="https://github.com/user-attachments/assets/db9d8714-e02d-4f62-a646-5b88e8bc9d53" />

Note: Yan LeCun has some harsh words for LLMs. I spent a few months doing various demos of his new JEPA approach to AI. From what I could tell its a rehash of the LLM model concept (just another transformer based UFA). I am still a bit confused by how Yan thinks this will make robots (1) intelligent, (2) able to perceive the world, (3) able to learn autonomously, or (4) safe enough to be allowed anywhere near humans (let alone in the home). Apparently Gemini (below) has been programmed ("trained") solely on text that supports LeCun's ideas.

<img width="515" height="180" alt="image" src="https://github.com/user-attachments/assets/43de3a08-96c5-4416-bcf1-6a36124d9187" />


#### 8.4  An AI guru who has far more modest expectations (and no empty promises) for AI (#376)

Andrew Ng is brilliant, soft-spoken and unassuming. This video is full of his brilliant insights (too many to list) on what AI really is. The biggest thing I took from this video is that he originally tried to study the human brain to understand how it hosts intelligence. But the brain was too complex, so he dropped the idea and instead focused on GPU-based binary AI. Such honesty is refreshing. This video is a must watch for anyone who really wants to understand AI.

【人工智能】AGI还早着呢 | 吴恩达 | Agentic AI | 规模化Scaling Laws瓶颈 | 持续学习难题 | 灾难性遗忘 | 开源模型优势 | 赋能人类 | 职业重构 | 行业泡沫

https://www.youtube.com/watch?v=D5rlQiSvbek 
 
<img width="106" height="117" alt="image" src="https://github.com/user-attachments/assets/7f3c96bf-b368-4194-80a0-99423a78da24" />

<br><br>






<!--  ===============================================================================================================

(OLD) Main concepts (P3b as an evolution of phases 1,2,3)

The idea is This phase P3b will be focused on agentic AI (what I jokingly refer to as eRobotic AI). My thinking:

- 1 no agent in P1 (the CNN just spits out whatever you input).. just a barebones UFA
- 2 agents are used in P2 and P3 (internal to LLM and optionally externally).
- 3 in P2/P3 LLMs and JEPA the iAgent (CPU) builds conversations, manages history, etc. The UFA (NN in GPU) can only spit out tokens that correspond to the tokens for the input (just like CNN with images).
- in P3 the focus was really on the UFA (NN) and "functional" intelligence (Kalman, etc). not much on the external agent aspect. so.....
- 3b P3b focuses on "agentic AI" is all the rage nowadays. And for good reason. I name it "eRobotic" = electronic robotic... (just thinking out loud)... the idea is that this is very much like P3 robotics. 
  - 3b.1 just like with P3, you want to operate on an external world (for P3b = electronic deterministic)
  - 3b.2 the world that you will operate on is very unforgiving
    - in P3 you could not allow the robot to damage or injure physical objects
    - in P3b must avoid damage to binary deterministic objects (DBs, OSs, avoid misuse of APIs, etc)
  - 3b.3 PROBLEM: you are dependent on a UFA in P3 (and P3b). unreliable, dangerous...
    - almost any human can be certified to operate dangerous machinery (cars, planes, etc)
    - NO UFA has been certified (governments are bending safety rules for Tesla FSD, Waymo, etc)
    - all traffic rules, infrastructure, are designed for human thought patterns, speeds, etc. 
  - 3b.4 SOLUTION: HUMAN MUST BE IN THE LOOP TO VERIFY
    - its ok for UFA to assist (drive assist, search engines, medical imagery analysis (note that JEPA does not even attempt at this point to do anything like surgery; its first applications will be medical analysis)
    - indeed, many of the claimed robotic performances are fake (humans are secretly controlling; Waymo monitoring drivers, humanoids being remotely contolled, etc)
    - but never in critical situations (FSD, medical surgery)



 ========================================================================================================
========================================================================================================
========================================================================================================
- Phase 1 drones (with CNN) (2.5  years ago).
- Phase 2 LLMs.
- Phase 3 robotics AI (early 2026).
- (now) Phase 3b agentic AI (I was working a year ago primarily on Langchain; AI agents have become much more interesting lately).
<img width="271" height="485" alt="image" src="https://github.com/user-attachments/assets/c34b929d-a5e8-4256-bf49-4e3a63a4f6f4" />



## Old 
- x1 Agentic AI **"on rails"** is the future of AI
- x2 Input junk into a transformer/CNN and you get junk output. Intelligence?
- x3 End users need a realistic (honest) assessment of AI
- x4 AI will never have intelligence, so how to move forward? Limit ("harness") AI inputs
- x5 My demo roadmap
- x6 My Substack posts
- x7 Youtube videos (4 YT videos that give great insight into agents) *(all have English subtitles and audio available)*

-->


<br><br>



<!--

## 1 The general public's honeymoon with AI (and its gurus) is over

In any business, hype or lying is bad for long-term business. Non-technical people are intelligent. They can (with time) figure out that AI (GPU-based "intelligence") is simulated (not artificial) intelligence. They may realize that AI tools are incredibly useful, even revolutionary, but they are starting to understand that claims of intelligence are simply false. "Fool me once shame on you, fool me twice shame on me". Business customers quickly change their attitude toward investments in AI after just one or a few failed projects (that were based on false assumptions).  

Examples of AI guru hype: 
- Section 8.3 near the end of this wiki page talks about a famous concept from one of my favorite AI gurus (Richard Sutton). Richard coined the term "bitter lesson" to describe how the “contents” of human minds are so “irredeemably” complex (I think he means intelligent) that AI can not fake human intelligence. That lesson is "bitter".
- Elon Musk recently said (or so I read) that in a year we will have AGI (super-duper super-human intelligence). This from the man who has been promising FSD "in a year" for over a decade (and has apparently abandoned that idea). Elon has fooled the public with his AI claims before. Hopefully this time around it will not be so easy. 

*One woman's faith in Elon Musk's empty AI promises almost got her and her child killed.*

<img width="375" height="333" alt="image" src="https://github.com/user-attachments/assets/2b2cd5ed-6ba8-44b2-97ab-cd765c186661" />

<br><br> 

## 2 The hype started 70 years ago with the word "intelligence"

When a human sees a printed word, the brain magically creates thoughts, imagination, concepts, etc etc. Its also magic that a human actually sees the words in the first place. 

An AI LLM sees nothing. It simply runs computations on the numerical representations the words and outputs numerical versions of the answer. Absolutely no thoughts, no imagination, no concepts. Non-experts are all smart enough to figure this out eventually.

*AI was first coined in 1955, when computers looked like this*

<img width="348" height="216" alt="image" src="https://github.com/user-attachments/assets/f77b50cc-2901-48f0-9bb3-87be702d54cf" />

<br><br> 

## 3 The brain plays a symphony; an LLM is a clocked number cruncher

Brain neuron connections are massively parallel. They are 3d structures with EM signals. The signals are not switched on a clock pulse (as in a computer). They form a platform that somehow hosts human intelligence (the most amazing thing in the universe).

<img width="395" height="190" alt="image" src="https://github.com/user-attachments/assets/ee497eaa-4edc-425e-bd2d-08a2df0f9293" />

GPU-based AI computers simply compute an output for the input on every clock pulse. The EM field interactions between connections are an annoyance, not an integral part of the LLM functionality. You could (theoretically) create a mechanical or [electromechanical relay](https://en.wikipedia.org/wiki/Relay) "GPU" that could perform the exact functionality of a GPU (but it would run many trillions of times slower).

<img width="515" height="163" alt="image" src="https://github.com/user-attachments/assets/ab3441bc-09d0-4fe1-9bbd-62000005be2e" />  
<img width="163" height="163" alt="image" src="https://github.com/user-attachments/assets/b389d9a3-2389-4b1c-8045-b316a7093121" />


<br>

*Note: Need to add sections 0 and 1 from https://ziptieai.substack.com/p/71-a-very-basic-ai-application-demo to this page.* 
- 1 The general public's honeymoon with AI (and its gurus) is over
- 2 The hype started 70 years ago with the word "intelligence"
- 3 The brain plays a symphony; an LLM is a clocked number cruncher


*This page is (WIP)*


This page describes basic agent concepts:

- 4 LLM outputs are unpredictable
- **5 AI agents "on rails" are the only way forward**
- 7 My Substack posts
- 8 Guru posts (mainly Youtube videos) **

** *The last section on this page "8.4 An AI guru who has far more modest expectations for AI" is an interview with Andrew Ng. The Youtube video in 8.4 is well worth watching.*

 To me he is the most influential AI guru who not only understands deeply the underlying concepts but also gives you nothing but straight talk (while Musk and the other AI titans claim super-duper super-human AI is just a few years away, Andrew says it will be decades.. if ever; he says the only way it will be sooner is if the AI titans redefine what super-human intelligence is). Andrew's style is very non-combative and polite, while remaining brutally honest.  


<br><br> 

## 4 LLM outputs are unpredictable

How can a python loop reliably interact with a model?



- If you input (1) junk or (2) good data that is too unlike anything the model has been programmed ("trained") on, then the (3) AI outputs the most probable match (an error).
- AI does not warn you when it outputs junk.

<img width="700" height="280" alt="image" src="https://github.com/user-attachments/assets/7ae0e5ca-cc80-44c0-a4dd-9e15f5875c82" />





## 5 AI agents "on rails" are the only way forward

 Question: How can a traditional binary deterministic (not AI, not "intelligent") program (the "agent") use AI (LLM) without crashing (on bad LLM output)?
Answer (the only answer): Constraining model inputs with "AI on rails" ("harness engineering").
 

<img width="384" height="241" alt="image" src="https://github.com/user-attachments/assets/b6cd976d-d030-483d-a12d-7583a3f7e641" />  <br>

This is the latest (third) iteration of prompt engineering.

<img width="472" height="242" alt="image" src="https://github.com/user-attachments/assets/09607540-7d76-476a-bbaf-bcb96bd43975" /> <br>



The term "AI on rails" I borrowed from [Ruby on rails](https://en.wikipedia.org/wiki/Ruby_on_Rails).

<img width="627" height="110" alt="image" src="https://github.com/user-attachments/assets/f6eaa4ca-0db2-4178-a976-635460cf00e8" />



<br><br> 
 

## 6 [My agent demos](https://github.com/terrytaylorbonn/auxdrone/wiki/3b%E2%80%902-Demo-roadmap)

My near term focus (after I get back to the USA) will be agents "on rails" (a year ago I focused mainly on Langchain and Langgraph). My possible goals:
- Create a mini AI-on-rails system from 0 that demos the main concepts (of systems like the Maven Smart System (MSS) (that has drastically shortened the length and suffering of the war in Iran)).
- Test the most common tools and apps (get to know the market)
- Create a fairly realistic project
- Document (1) steps and (2) concepts (my own take on these systems).

https://youtu.be/mNhHjkf_ahM?t=468

<img width="523" height="320" alt="image" src="https://github.com/user-attachments/assets/f6c0adfc-f63f-4b71-93fc-f7365d6ea232" />
------------------------------------------------------------------------------------ 





-->





