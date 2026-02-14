26.0214 [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)

<br>

(PAGE REORG 26.0208-14) This wiki documents my work with AI (for a conceptual summary see [Substack #66](https://ziptieai.substack.com/p/66-conceptual-comparison-human-ai)). I alone (with the help of ChatGPT) determined the structure, content, and main concepts. [About the author](https://github.com/terrytaylorbonn/auxdrone/wiki/About-the-author).

*Note: In the PHASES 4-1 below (latest phases at top), UFA = universal function approximator. This the best description of what an LLM transformer (TF) really is (LLM = TF = internal agent). The logic of many functions can be described as equations. But some (such as language) are far too complex. So a NN (neural network) is used as a UFA whose "coefficients" are "trained" into the NN using real world data.*

<br>

<!-- 55555555555555555555555555555555555555555555555555555555555555555555555555555555555555555555555555555555555555 -->

### **PHASE 4 (FUTURE 2027++)**

- ZAI 5 — [GI](https://github.com/terrytaylorbonn/auxdrone/wiki/GI) (genuine intelligence). **In the GPU-/CPU-based AI (simulated intelligence) world, terms like "neural network", "intelligence", "belief", "observation", etc have vastly different meanings than in the biological world (true intelligence)** (see my related [Substack post #64](https://ziptieai.substack.com/p/64-the-sophistry-of-agi)).  In the future world of GI (hosted on 3d electronic substrates), the meanings of such terms will match or align closely with those in the biological world. <!-- This will inevitably result in humanity learning costly lessons about what it means to "play with (the GI) fire". -->

   <img width="80" height="75" alt="image" src="https://github.com/user-attachments/assets/7a093d8d-5da8-4eb2-b298-e59d9dc27ee9" /> <img width="490" height="62" alt="image" src="https://github.com/user-attachments/assets/9bd17a0c-961c-4e70-be45-0aa7e14bc9d3" />


<!-- 44444444444444444444444444444444444444444444444444444444444444444444444444444444444444444444444444444444444 -->

- ZAI 4 — [ZAI Books](AI-books). Bringing it all together in one conceptual whole **(see [Substack #66](https://ziptieai.substack.com/p/66-conceptual-comparison-human-ai) for the basic idea)**. Books/blogs/videos summarizing my take on ZAI 1-3 AI (and ZAI 5 GI). To be distilled from the docx [lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO).
 
   <img width="80" height="80" alt="image" src="https://github.com/user-attachments/assets/d8c567a3-f4a8-4a9a-b9b3-9fe5a7f26f15" />


<!-- 333333333333333333bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb -->

### **PHASE 3 (2026): Robotic intelligence (RI)**. This the current focus. 

- **SUMMARY:** RI is 
  - Input -> computation -> output. Simulation of intelligent comprehension of the external world (there is no real intelligence).
  - (3b) "Agents" . They interface between the external world and the AI "sensors". 
  - (3a) AI "sensors" 
    - internal NN world models (JEPA) (inputs->iAgent->TF and TF->iAgent->outputs) (model transformers) use UFAs (universal function approximators, NNs) because no pure function can describe the complex logic
    - internal deterministic functions (f(x)) that define world physics. 
   <img width="194" height="153" alt="image" src="https://github.com/user-attachments/assets/15d4514b-57e7-4608-b9ed-fb13099c6667" /> 

- **ZAI 3b — Robotic control agents (see [Robotic AI demos](https://github.com/terrytaylorbonn/auxdrone/wiki/Robotic-AI-demos))**. The agent perceives the state of the external world, imagines action results using its own internal world model, chooses an action, and then interacts with the external world via actuators. 
 
   <img width="80" height="70" alt="image" src="https://github.com/user-attachments/assets/fd4f9620-dded-49bf-bcc0-eef5b78e8753" />  <img width="80" height="80" alt="image" src="https://github.com/user-attachments/assets/d275b239-ce43-4406-98f6-564200b4231d" /> 

<!-- 333333333333333333aaaaaa11111111111111111111111111111111111111111111111111111111111 -->

- **ZAI 3a1 — JEPA Sensor ++ Simulation ("imagination") (see [Robotic AI demos](https://github.com/terrytaylorbonn/auxdrone/wiki/Robotic-AI-demos))**.  
  - (5 NNs; for demos see [#525_RAI-5_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)) [JEPA world model (latent predictive representation)](https://github.com/terrytaylorbonn/auxdrone/wiki/TF-vision-JEPA). State becomes learned + predictive; enables simulation, imagination, planning. SIMULATION would be like "testing" prompt seqs in LLM, then choosing the best one based on output (for Robot, you want to research the results of actions before actually sending implementing those actions). <br>  <img width="83" height="77" alt="image" src="https://github.com/user-attachments/assets/6b23f274-9996-44c3-872c-c23122c91e8d" /> <img width="70" height="70" alt="image" src="https://github.com/user-attachments/assets/4268f55f-2dd3-4f83-a861-452e1bd1688e" />


<!-- 333333333333333333aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa -->

- **ZAI 3a — Robotic sensor (world model NN or deterministic function) demos (see [Robotic AI demos](https://github.com/terrytaylorbonn/auxdrone/wiki/Robotic-AI-demos))**. Drones (ZAI 1) rely on forgiving physical dynamics (air, inertia) to absorb error, but close-range robots and self-driving systems operate in unforgiving environments where errors cannot be tolerated (making functionality like uncertainty-aware belief maintenance a core requirement). 
  - (4 NNs; for demos see [#524_RAI-4_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)) Neural assist (correction / uncertainty / measurement learning). NNs that improve state estimation. NN improves belief quality but does not replace explicit state. residuals. <br> <img width="83" height="77" alt="image" src="https://github.com/user-attachments/assets/6b23f274-9996-44c3-872c-c23122c91e8d" /> <img width="70" height="70" alt="image" src="https://github.com/user-attachments/assets/4268f55f-2dd3-4f83-a861-452e1bd1688e" />
  - (2 FUNCTIONS; for demos see [#522_RAI-2_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)) Deterministic world state (explicit belief). Explicit math world (Geometry, tracking, Kalman-style state, occlusion, persistence). <br> <img width="80" height="70" alt="image" src="https://github.com/user-attachments/assets/fd4f9620-dded-49bf-bcc0-eef5b78e8753" /> <img width="162" height="80" alt="image" src="https://github.com/user-attachments/assets/7f673587-78e8-426b-9e05-519f3efa664c" /> <img width="70" height="70" alt="image" src="https://github.com/user-attachments/assets/4268f55f-2dd3-4f83-a861-452e1bd1688e" />
  - (1 NNs) Perception from raw pixels; CNN / ViT features, detection, segmentation (but don’t model dynamics; CNN/ViT features, no world model, No state, no dynamics, no belief). <br> <img width="83" height="77" alt="image" src="https://github.com/user-attachments/assets/6b23f274-9996-44c3-872c-c23122c91e8d" /> <img width="70" height="70" alt="image" src="https://github.com/user-attachments/assets/4268f55f-2dd3-4f83-a861-452e1bd1688e" />


<!-- 2222222bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb -->

### **PHASE 2 (2024-2025): LLMs**. 

The latest AI tools (LLMs like GPT) made MERN stack dev (ZAI 1.4) vastly more efficient. These tools were obviously the future. I shifted my focus. <br>    

**SUMMARY:** LLM AI is: 
  - Input -> computation -> output. There is no real intelligence.
  - (2b) "iAgents" (internal model agents) that interface between input and TF. they create the illusion of intelligent conversation.
  - (2a) AI "sensors" (model transformers) use UFAs (universal function approximators, NNs) because no pure function can describe the complex logic
   <img width="304" height="90" alt="image" src="https://github.com/user-attachments/assets/ea016d17-be3b-44f7-9039-67970867ca62" />

- **ZAI 2b — TF control agent (binary programmed logic) demos: [AI LLM stacks](https://github.com/terrytaylorbonn/auxdrone/wiki/AI-stacks)** (shows demos of MERN stack access to self-deployed LLMs). An LLM has an internal  agent (iAgent) that controls the UFA sensor (TF). This combination creates the simulation of intelligence. Note that you can also create your own (external) agent (the common meaning of the word "agent") that allows you to control the LLM programmatically (instead of typing in chat prompts). 

   <img width="80" height="70" alt="image" src="https://github.com/user-attachments/assets/fd4f9620-dded-49bf-bcc0-eef5b78e8753" /> <img width="80" height="80" alt="image" src="https://github.com/user-attachments/assets/2d15756b-8daa-4691-b568-594faefcf572" /> <img width="500" height="75" alt="image" src="https://github.com/user-attachments/assets/ba9906f1-f6e4-4d6c-92c3-e1f7ed21f1d1" /> 

<!-- 2222222aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa -->

- **ZAI 2a — UFA sensors: transformers (TFs):** Language TFs (GPT-3) are the core token sequence generators inside LLMs (storyline recognition for "language models"). You input a prompt and the current accumulated response words, and the LLM gives a single output that is decoded to give you the next word (repeat the cycle to get more response words). To me TF is also a "sensor".

   <img width="83" height="77" alt="image" src="https://github.com/user-attachments/assets/6b23f274-9996-44c3-872c-c23122c91e8d" /> <img width="600" height="75" alt="image" src="https://github.com/user-attachments/assets/5d1a9ceb-7667-4569-a216-30e912df89d7" /> 

### **PHASE 1x (2024): WEBSITE DEV** (side trip that got me interested in LLMs programming)

- I never really used AI tools for drone AI dev. I was working (mainly Chinese) HW and open source (chaos) SW, and doing test flights. Not the kind of thing you could use ChatGPT very effectively for (just used search engines). I dont think ChatGPT (at least then) had be programmed (learned) AI tech. 
- But then I discovered LLM AI when programming [Tech (MERN) stacks](https://github.com/terrytaylorbonn/auxdrone/wiki/Tech-stacks). The drone (ZAI 1) market was saturated, working in Ukraine was not the best idea, and I was spending all my time on debugging open source SW and Chinese components. I shifted focus to refreshing my website dev skills.  I focused mainly on MERN stacks (but rather unexpectedly, my interest quickly shifted to the AI tools (LLMs, ChatGPT) I was using to quickly create MERN stacks). <br>   <img width="80" height="80" alt="image" src="https://github.com/user-attachments/assets/ba571c7d-1794-4ad8-a8e1-5928df420aa5" />

### **PHASE 1 (2023-2024): DRONES** (my first programming with AI (CNNs))

ZAI 1 — [AI Drones](AI-drone-overview). The goal was to build AI (CNN object recognition) drones in Ukraine 
(AI includes code assist, search engines, "fuzzy" logic, etc.. but this is the first time I programmed an AGENT + NN).
Note: For drone building part, FPV and Pixhawk builds, see EPIC 1 - [Build/fly FPV drone](https://github.com/terrytaylorbonn/auxdrone/wiki/Epic-1-Build-and-fly-FPV-drone) and  - EPIC 2 - [Build/fly Pixhawk drone](https://github.com/terrytaylorbonn/auxdrone/wiki/Epic-2-Build-and-fly-Pixhawk-drone). 

<img width="407" height="92" alt="image" src="https://github.com/user-attachments/assets/01df3109-5f88-428b-b593-575afbc95e41" />


  - 1b Autonomous flight (AGENT (+Pixhawk + Jetson Nano + CNN object recognition (on Nano/PI)). For details see  EPIC 4 – [Basic Autonomy](Epic-4-Basic-autonomy), EPIC 5 – [Advanced Autonomy](Epic-5-Advanced-autonomy).  <br>   <img width="80" height="70" alt="image" src="https://github.com/user-attachments/assets/fd4f9620-dded-49bf-bcc0-eef5b78e8753" />  <img width="80" height="60" alt="image" src="https://github.com/user-attachments/assets/1ac2dc77-f0a2-40a7-8bd9-44c19a7981f0" />    
  - 1a Deterministic (functions) and UFA (NN) sensors
    - Image CNNs (vision AI used on drones). [Add AI to Pixhawk drone](Epic-3-Add-AI-to-Pixhawk-drone), [10.3 SITL AP AI Yolo obj recog](10.3-SITL-AI-yolo-obj-recog). CNN study is good prep for TFs (2024). A CNN is similar to TF. You input many pixels, and you get a single output that decode to determination the image classification (therefore I refer to it as a "sensor"; it senses something). THIS WAS EASIER THAN KALMAN because just used pre-trained model on Nvidia Jetson Nano via API. <br>   <img width="83" height="77" alt="image" src="https://github.com/user-attachments/assets/6b23f274-9996-44c3-872c-c23122c91e8d" /> <img width="70" height="70" alt="image" src="https://github.com/user-attachments/assets/4268f55f-2dd3-4f83-a861-452e1bd1688e" /> 
    - [15.1 AI Kamikadze](15.1-AI-Kamikadze) (Kalman, PID). Very complex (dealing with actual equations). <br> <img width="162" height="80" alt="image" src="https://github.com/user-attachments/assets/7f673587-78e8-426b-9e05-519f3efa664c" /> <img width="70" height="70" alt="image" src="https://github.com/user-attachments/assets/4268f55f-2dd3-4f83-a861-452e1bd1688e" />

<br>

*The "Aux" in "Auxdrone" is part of the name of an NGO I was working with that was active in Ukraine.*

<!-- ############################################################################################## -->
<!-- ############################################################################################## -->
<!-- ############################################################################################## -->
<!-- ############################################################################################## -->

<!-- 

   ![image](https://github.com/user-attachments/assets/b249c820-34f7-4169-90b1-26b39705df9d)

  - Web media
    - [ziptieai.com](https://ziptieai.com/) (AI drones main site)
    - [docs.ziptieai.com](https://docs.ziptieai.com/) (AI drones docs)
    - [Youtube](https://www.youtube.com/playlist?list=PLmnFkPProsgNIudvrzATlQk4UHZL5kDlg) (first draft) -->

<!-- 
  - [AI LCM stacks](https://github.com/terrytaylorbonn/auxdrone/wiki/AI-LCM-stacks) (future)
 (renamed from "AI API sandbox" 25.0419)
-->


<!-- 
![image](https://github.com/user-attachments/assets/ea5b95f8-a3b8-4285-86cb-31985759b446) <br>
... and [attitude is everything!](https://www.youtube.com/watch?v=2vPVdZWhuM8)
-->
<!-- Main sections:
  - APIs
  - API-docs
  - Stacks (MERN)
  - AI (LLMs) 
  - [Sandbox concepts](https://github.com/terrytaylorbonn/auxdrone/wiki/4.0-AI-concepts)
  - [AI concepts](https://github.com/terrytaylorbonn/auxdrone/wiki/AI-disclaimers)
  - [About the author](About-the-author)
  - Stack deployments (especially the **[MAIN STACK](Main-deployment)**)
  - Doc deployments (**[MAIN DOC](Main-doc-deployments)**)
  - Lab notes 
    - #2 Stacks/frameworks 
    - #1 APIs/API-docs 
    - #3 Deployment (of the APIs/API-docs, stacks/frameworks)  
    - #4 Doc/chat sites 
    - #5 API management -->
<!--
[Eric Schmidt: "I want America to win"](https://youtu.be/ziqFyysY_eU?t=877) (me: "Why not both?"). An interesting discussion about Ziptie topics: AI, LLMs, brilliant Chinese AI tech, Drone AI, and the Ukraine war.
-->

<!-- - **[API sandbox](API-sandbox)**. I started the API sandbox [(why the switch back to APIs)](Why-the-switch-from-drones-to-APIs) in Sep 2024 focusing on tech demos for:
  - [1 Localhost](1-Dev-local). APIs (REST, GraphQL) + API-docs on localhost.  
  - [2 Deploy](2-Deploy). AWS, GCP, Vercel, Netlify, etc. 
  - [3 API management (TODO)](3-API-management). Apigee, Kong, etc.
  - [4 Web frameworks](4-Frameworks). Astro, Django, etc.
  - [5 Other](5-Other). Git/Github, etc.
 -->





<!-- is organized by epics. Tech details (lab notes) are on the [gdrive](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm). -->

<!-- 

findstr /s /i "#238" *.*, git clone https://github.com/terrytaylorbonn/auxdrone.wiki.git

What's new:
 - *(WIP) 24.1104 1_#108_()_django_react_TIM_v01_24.1105.docx Django & React Web App Tutorial - Authentication, Databases, Deployment & More... [Tech With Tim](https://www.youtube.com/@TechWithTim) https://www.youtube.com/watch?v=c-QsfbznSXI* 

- *24.1114 [Demo deployment](https://github.com/terrytaylorbonn/auxdrone/wiki/Demo-deployments) **[https://django.ziptieai.net](http://django.ziptieai.net/)** ([#120](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)) (Django on EC2 with ziptieai.net subdomain and SSL)*
- *24.1113 [Demo deployment](https://github.com/terrytaylorbonn/auxdrone/wiki/Demo-deployments) **[https://free.ziptieai.net](https://free.ziptieai.net/)** [#234](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) (EC2 nodejs with ziptieai.net subdoman and SSL)*
- *24.1105 Excellent NextJS/React from Traversy ([1_#106_(OK)_nextjs_react_TRAVERSY_v01_24.1104.docx](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)).*
- *24.1102 Great nestjs tutorial ([1_#101_(OK)_nestjs_v02_24.1102.docx](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)) from Dave Gray, all worked.*
- *24.1029 Sandbox with Swagger, LightSail (AWS), npm, etc ([swagger.ziptieAI.net/api-docs (sandbox) #227b](https://swagger.ziptieai.net/api-docs/)).*
- *24.1022 [Kalman tutorial (WIP)](https://github.com/terrytaylorbonn/auxdrone/wiki/Kalman-tutorial)*

-->

<!--
---

#### Why a wiki with docx's on a gdrive? 

I've never found a big-picture step-by-step overview of how to get started building and flying (autonomous AI) drones. The closest thing I found was the original Youtube playlist that was the starting point for [SITL (simulation)](Part-10-SITL). It took me almost 2 months to get through that simulation **and document all the details** (the Youtube videos were almost 5 years old; there were a lot of problems). But it was a start. 

After that I (and more importantly Youtube AI algorithms) scoured Youtube for any **related** demos that I could get working (determining what "related" was was not easy). I documented what I did in the docx's (Word files) and put them on the gdrive. I created this Wiki as a big-picture overview (of the core instructions in the docx's). Low-level hands-on experience was critical for understanding the big picture concepts. I reorganized this Wiki at least 20 times (I use wiki because I can easily reorganize the wiki site and its very easy to use). 

This ecosystem (Youtube demos, docx's, Wiki, along with Youtube/Google AI search and sites like StackOverflow) made it possible for a lone wolf like myself to succeed in getting all of this running. As for building actual drones, Amazon with its one-day delivery, product rating system, and AI search algorithms was key. All-in-all it was a lot more of a challenge than you would think just by looking at this rough-draft wiki and the gdrive docx's (basically rough lab notes that provide very accurate and detailed instructions).  

Note: Lab notes are not user docs. And transforming them into user docs takes time. After hacking away at some strange problem and documenting everything I did in docx lab notes (maybe for several days), separating the wheat (what fixed the problem) from the chaff (without losing a single grain of invaluable wheat) is not simple. This invariably involves replicating the original tests. I have replicated the [core SITL doc (10.1)](10.1-SITL-core) instructions on a clean Linux partition at least 5 times. The effort to replicate the build process for an autonomous AI drone is (at least for now) is currently not planned.

-->


<!--   - 2b.2 LLMs (GPT-3) (2025). See [2.2c stacks](AI-stacks), [2.2a deployments](LLM-stacks-%5C-2-Demo-deployments), [2.2b LLM APIs](AI-API-notes)).  -->
