26.0502 (0425) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)

<br>

**Most of my activity has switched for now to the [ZiptieAI.com](https://ziptieai.com/) website (I will update this wiki later).**

This wiki documents my work with artificial intelligence. The structure, content, and main concepts were developed independently, with assistance from ChatGPT as a research and learning tool. [ZiptieAI.com](https://ziptieai.com/). [About the author](https://github.com/terrytaylorbonn/auxdrone/wiki/About-the-author).

<!-- ------------------------------------------------------------------------------------------------------------
*Note: The light bulb icon in the text below marks where (according to GPT) “intelligence” occurs — running on GPU-based code (UFA NN) or a CPU-based deterministic function. I dont agree with the assessment that this has anything to do with real intelligence.*
.[Core AI](https://github.com/terrytaylorbonn/auxdrone/wiki/Core-AI)
While working through the five AI development phases listed below (my personal AI development plan) over the past two years, I repeatedly asked a simple question: what are the minimum requirements for an application to legitimately claim “AI inside”? The concept of [Core AI](https://github.com/terrytaylorbonn/auxdrone/wiki/Core-AI-concepts) answers this question in the simplest way possible.
---------------------------------------------------------------------------------------------------------   -->

<br>

### AI [concepts](https://github.com/terrytaylorbonn/auxdrone/wiki/Core-AI-concepts)

<!-- --------------------------------------------------------------------------------------------------------------------------------
### [Agentic AI](https://github.com/terrytaylorbonn/auxdrone/wiki/Agentic-AI)). Practical systems that can interact reliably with real-world environments.
<img width="505" height="264" alt="image" src="https://github.com/user-attachments/assets/4cd33888-077f-4a7f-b4fb-b0c6692642a6" />
<img width="500" height="144" alt="image" src="https://github.com/user-attachments/assets/ab04bf77-d88e-4cbe-9da4-28087c8101a2" />
------------
My current primary focus is designing agent-based AI systems that leverage the capabilities of modern foundation models. The goal is to build 
My recent Substack posts about agents:
- #70 https://ziptieai.substack.com/p/70-ai-is-simply-a-new-tool-to-allow
- #69 https://ziptieai.substack.com/p/69-the-future-of-ai-platforms-aips
- #68 https://ziptieai.substack.com/p/68-what-is-an-ai-platform
https://youtu.be/mNhHjkf_ahM?t=468
<img width="523" height="320" alt="image" src="https://github.com/user-attachments/assets/f6c0adfc-f63f-4b71-93fc-f7365d6ea232" />
-------
<img width="131" height="121" alt="image" src="https://github.com/user-attachments/assets/49d259a7-cf8f-4eae-ac18-d9801c5bf4d0" />
<img width="198" height="153" alt="image" src="https://github.com/user-attachments/assets/8be69ae3-7f0a-426e-9097-c825e6195872" /> 
-------------------------------------------------------------------------------------------  -->

### Project phases:
- **4 (2026) [Agentic AI](https://github.com/terrytaylorbonn/auxdrone/wiki/Agentic-AI)** (current focus)
- 3 (2026): [Robotic AI](https://github.com/terrytaylorbonn/auxdrone/wiki/Robotic-AI-demos)
- 2 (2024-2025): [LLMs](https://github.com/terrytaylorbonn/auxdrone/wiki/AI-stacks) 
- 1 (2023-2024): [AI Drones](AI-drone-overview)

<!-- --------------------------------------------------------------------------------------------------
- 4 [Study](https://github.com/terrytaylorbonn/auxdrone/wiki/Author's-AI-focus), [books](https://github.com/terrytaylorbonn/auxdrone/wiki/AI-books), [videos](https://www.youtube.com/@ziptieai), and [blogs](https://substack.com/@ziptieai)
*OLD [Phase 1-3b concepts](https://github.com/terrytaylorbonn/auxdrone/wiki/Phase-concepts)*
-----
The LLM TF NN (transformer neural network) is a UFA that can input previously unknown combinations of tokens (that the TF was never "trained on") but still produce (99.9...% of the time) a correct token response. **There is a trade off however: The output is determined by probability statistics, and can therefore fail** (even for valid input). Note that such failures do not occur with deterministic functions. *In the diagrams below, the light bulb icon (below) signifies the "intelligent" response of a  UFA (GPU) or deterministic function (CPU).* 
------------------------------------------------------------------------------------------------- -->

<br>

### **PHASE 4 (2026): [Agentic AI](https://github.com/terrytaylorbonn/auxdrone/wiki/Agentic-AI)** (current focus) 

My primary focus is designing agent-based AI systems that leverage the capabilities of modern foundation models together with structured world representations. The goal is to build practical systems that can interact reliably with real-world environments. *See Substack post [#73 Understanding Palantir Maven through demos](https://ziptieai.substack.com/p/73-understanding-palantir-maven-through).*

<img width="390" height="120" alt="image" src="https://github.com/user-attachments/assets/e66e090b-4bba-4704-aedb-966ba2626e74" />  

<!-- -----------------------------------------------------------------------------
<img width="330" height="161" alt="image" src="https://github.com/user-attachments/assets/7cd4a6f8-0f73-4bce-90d8-797f5649d399" />
<img width="555" height="290" alt="image" src="https://github.com/user-attachments/assets/4cd33888-077f-4a7f-b4fb-b0c6692642a6" />
<img width="485" height="160" alt="image" src="https://github.com/user-attachments/assets/53f29094-508a-444d-9ba3-1b397aacb417" /> 
---------------------------------------------------------------------------------------  -->

<br><br>

### **PHASE 3 (2026): [Robotic AI](https://github.com/terrytaylorbonn/auxdrone/wiki/Robotic-AI-demos)**

<!-- ----------------------------------------------------------------------------------------------------
*(1) Drones (phase 1) rely on forgiving physical dynamics (air, inertia) to absorb error, but close-range robots and self-driving systems operate in unforgiving environments where errors cannot be tolerated. This makes functionality like uncertainty-aware belief maintenance a core requirement. (2) Though not shown in my current set of demos, LLMs (phase 2) (for text/audio) could serve as communication between the robot and human.*    Drones rely on forgiving physical dynamics (air, inertia) to absorb error, but close-range robots and self-driving systems operate in unforgiving environments where errors cannot be tolerated. This makes functionality like uncertainty-aware belief maintenance a core requirement. For details see [Robotic AI demos](https://github.com/terrytaylorbonn/auxdrone/wiki/Robotic-AI-demos) (these demos focus on basic algorithms). The following diagram shows the core RI components. 
------------------------------------------------------------------------------------------------ -->

Unlike drones, which benefit from forgiving physical dynamics, close-range robots and autonomous systems operate in environments where small errors cannot be tolerated. This makes uncertainty-aware belief and reliable world modeling essential. The [demos]((https://github.com/terrytaylorbonn/auxdrone/wiki/Robotic-AI-demos)) in this phase focus on the core algorithms required to maintain and use an internal representation of the world. The diagram below shows the main Robotic AI components.

<img width="490" height="120" alt="image" src="https://github.com/user-attachments/assets/da9033cd-bb79-4b14-80a9-ac71bf8e1a94" />

- **3.1 Robotic control agent**.  The control agent perceives the external world, predicts action outcomes using an internal world model, selects an action, and interacts with the environment through actuators. This forms a continuous closed loop: perceive → predict → decide → act. See the [demos](https://github.com/terrytaylorbonn/auxdrone/wiki/Robotic-AI-demos). <br>  <img width="84" height="67" alt="image" src="https://github.com/user-attachments/assets/335acc94-68a6-4490-b32e-e4ba29612f23" /> <img width="80" height="70" alt="image" src="https://github.com/user-attachments/assets/fd4f9620-dded-49bf-bcc0-eef5b78e8753" />  <img width="80" height="80" alt="image" src="https://github.com/user-attachments/assets/d275b239-ce43-4406-98f6-564200b4231d" />
- **3.2 Perception (CNN / ViT)**. CNN and ViT models perform feature extraction, detection, and segmentation from sensor input. They provide observations but do not maintain state, dynamics, or belief about the world. <br>  <img width="83" height="77" alt="image" src="https://github.com/user-attachments/assets/6b23f274-9996-44c3-872c-c23122c91e8d" /> <img width="70" height="70" alt="image" src="https://github.com/user-attachments/assets/4268f55f-2dd3-4f83-a861-452e1bd1688e" />
- **3.3 Deterministic World State (Explicit Belief)**. The system maintains an explicit mathematical representation of the world using geometry, tracking, Kalman-style state estimation, occlusion handling, and persistence. This deterministic belief provides a stable internal world model. For details see [#522-RAI-2_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO).   <br> <img width="80" height="70" alt="image" src="https://github.com/user-attachments/assets/fd4f9620-dded-49bf-bcc0-eef5b78e8753" /> <img width="200" height="73" alt="image" src="https://github.com/user-attachments/assets/8f6da3e5-19b8-4c16-88d0-04b3baae2537" />  <img width="70" height="70" alt="image" src="https://github.com/user-attachments/assets/4268f55f-2dd3-4f83-a861-452e1bd1688e" />
- **3.4 Neural Assist (Correction / Uncertainty / Measurement Learning)**. Neural networks refine the deterministic state by correcting errors, estimating uncertainty, and improving measurement quality. They enhance the belief but do not replace the explicit state. For details see [#524-RAI-4_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)).  <br> <img width="83" height="77" alt="image" src="https://github.com/user-attachments/assets/6b23f274-9996-44c3-872c-c23122c91e8d" /> <img width="70" height="70" alt="image" src="https://github.com/user-attachments/assets/4268f55f-2dd3-4f83-a861-452e1bd1688e" />
- **3.5 JEPA++ World Model and Simulation**. JEPA-based models enable internal simulation of world dynamics. The system can apply actions to its internal model and predict resulting changes without affecting the real world, enabling imagination, planning, and decision-making under uncertainty. For details see [#525_RAI-5_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) and [JEPA world model](https://github.com/terrytaylorbonn/auxdrone/wiki/TF-vision-JEPA).   <br>  <img width="83" height="77" alt="image" src="https://github.com/user-attachments/assets/6b23f274-9996-44c3-872c-c23122c91e8d" /> <img width="165" height="152" alt="image" src="https://github.com/user-attachments/assets/38c30d51-c0b6-4598-bdd6-b3948922fd44" /> <img width="70" height="70" alt="image" src="https://github.com/user-attachments/assets/4268f55f-2dd3-4f83-a861-452e1bd1688e" />

<br><br>

### **PHASE 2 (2024-2025): [LLMs](https://github.com/terrytaylorbonn/auxdrone/wiki/AI-stacks)** 

I developed a range of LLM-based systems including remote and local models, fine-tuned deployments, custom interfaces, agents, MCP, and RAG workflows. These demos explored how neural networks can model complex relationships beyond explicit programming. The diagram below shows the core LLM ecosystem structure. See [AI LLM stacks](https://github.com/terrytaylorbonn/auxdrone/wiki/AI-stacks) for deployed demos. 

<img width="620" height="109" alt="image" src="https://github.com/user-attachments/assets/6121f965-d37c-446f-81f2-60a737a4f7da" />
<!-- <img width="520" height="120" alt="image" src="https://github.com/user-attachments/assets/e553c755-6348-4b8a-9107-90533004a516" /> 
<img width="690" height="120" alt="image" src="https://github.com/user-attachments/assets/9782f645-1bc6-4ab7-af91-6ffedb8edf81" /> -->

- **2.1 External Agent (CPU)**. The external agent is a deterministic program that connects an application (typically a Python script) to the LLM. It prepares inputs, calls the model, and processes outputs. It contains only explicit control logic and no neural network. <br> <img width="80" height="70" alt="image" src="https://github.com/user-attachments/assets/fd4f9620-dded-49bf-bcc0-eef5b78e8753" /> 
- **2.2 Internal LLM Agent (iAgent, CPU)**. The internal agent manages interaction between the chat interface and the Transformer. It maintains conversation history, formats prompts, and controls response generation. Together with the Transformer, it forms the system’s functional “intelligence”. <br> <img width="80" height="70" alt="image" src="https://github.com/user-attachments/assets/fd4f9620-dded-49bf-bcc0-eef5b78e8753" /> 
- **2.3 Transformer (TF) — Neural Network (UFA)**. The Transformer is the neural network inside the LLM and acts as a Universal Function Approximator. It maps input tokens to output tokens by modeling complex learned relationships, enabling flexible but non-deterministic responses. <br>  <img width="83" height="77" alt="image" src="https://github.com/user-attachments/assets/6b23f274-9996-44c3-872c-c23122c91e8d" /> <img width="70" height="70" alt="image" src="https://github.com/user-attachments/assets/4268f55f-2dd3-4f83-a861-452e1bd1688e" />

<!-- --------------------------------------------------------------------------------------------------------------
<img width="95" height="66" alt="image" src="https://github.com/user-attachments/assets/795d67fe-7aee-44c6-8f4d-fa0eebd10068" /> 
openAI logo + light bulb explanation  <img width="80" height="80" alt="image" src="https://github.com/user-attachments/assets/2d15756b-8daa-4691-b568-594faefcf572" /> <img width="500" height="75" alt="image" src="https://github.com/user-attachments/assets/ba9906f1-f6e4-4d6c-92c3-e1f7ed21f1d1" />  <img width="600" height="75" alt="image" src="https://github.com/user-attachments/assets/5d1a9ceb-7667-4569-a216-30e912df89d7" /> 
-------------------------------------------------------------------------------------------------------------- -->

<br>

### **PHASE 1 (2023-2024): [AI Drones](AI-drone-overview)**

I built AI drones using CNN-based object recognition while in the USA and Ukraine. Initial flight tests ([FPV](https://github.com/terrytaylorbonn/auxdrone/wiki/Epic-1-Build-and-fly-FPV-drone) and [Pixhawk](https://github.com/terrytaylorbonn/auxdrone/wiki/Epic-2-Build-and-fly-Pixhawk-drone)) were conducted in a small workshop environment. The system combined physical drone hardware with onboard AI for perception and tracking.

<img width="560" height="125" alt="image" src="https://github.com/user-attachments/assets/148ca004-565b-40a4-ad83-85f7a9df0ddb" />

- **1.1 AI Drone Platform (Pixhawk).** The drone included a camera, STM32 flight controller, sensors (air pressure, GPS, etc.), and ESCs controlling the motors. This formed the deterministic control and sensing layer of the system. See [Basic Autonomy](Epic-4-Basic-autonomy).  <br>  <img width="84" height="67" alt="image" src="https://github.com/user-attachments/assets/335acc94-68a6-4490-b32e-e4ba29612f23" />  <img width="78" height="76" alt="image" src="https://github.com/user-attachments/assets/19c29ff3-57c6-457f-9c40-0f5112987461" />  <img width="66" height="70" alt="image" src="https://github.com/user-attachments/assets/85449821-98b8-4622-bf28-4d46eafa4577" />    
- **1.2 Jetson Nano Companion Computer (AI).** An Nvidia Jetson Nano served as the companion computer (CC), providing GPU compute for running neural network models onboard the drone. <br>  <img width="108" height="77" alt="image" src="https://github.com/user-attachments/assets/c69041ef-1a29-4138-ad92-7ae070339320" />   
- **1.3 Deterministic Tracking and Control**. Object tracking relied on explicit mathematical algorithms (geometry, Kalman-style tracking, state estimation). Implementing these deterministic methods was often more complex than calling a neural network API. See [Advanced Autonomy](Epic-5-Advanced-autonomy) and [Kalman algorithm](15.1-AI-Kamikadze).   <br> <img width="80" height="70" alt="image" src="https://github.com/user-attachments/assets/fd4f9620-dded-49bf-bcc0-eef5b78e8753" />  <img width="200" height="73" alt="image" src="https://github.com/user-attachments/assets/8f6da3e5-19b8-4c16-88d0-04b3baae2537" />  <img width="70" height="70" alt="image" src="https://github.com/user-attachments/assets/4268f55f-2dd3-4f83-a861-452e1bd1688e" />
- **1.4 CNN Object Recognition (GPU)**. The Jetson Nano GPU ran a CNN that processed camera input to detect and classify objects. This provided the perception layer used by the drone for autonomous behavior. See [Pixhawk drone AI](Epic-3-Add-AI-to-Pixhawk-drone) and [drone AI simulation](10.3-SITL-AI-yolo-obj-recog) (simulation).  <br>   <img width="83" height="77" alt="image" src="https://github.com/user-attachments/assets/6b23f274-9996-44c3-872c-c23122c91e8d" /> <img width="70" height="70" alt="image" src="https://github.com/user-attachments/assets/4268f55f-2dd3-4f83-a861-452e1bd1688e" /> 

<br>

<!-- ---------------------------------------------------------------------------------------------------------------------- 
<img width="131" height="121" alt="image" src="https://github.com/user-attachments/assets/49d259a7-cf8f-4eae-ac18-d9801c5bf4d0" />
-----------------
### **PHASE 4: [Study](https://github.com/terrytaylorbonn/auxdrone/wiki/Author's-AI-focus), [books](https://github.com/terrytaylorbonn/auxdrone/wiki/AI-books), [videos](https://www.youtube.com/@ziptieai), [blogs](https://substack.com/@ziptieai)**
----
This project forms the foundation for future work. Planned directions include formal [study](https://github.com/terrytaylorbonn/auxdrone/wiki/Author's-AI-focus) of robotics and AI, writing [books](AI-books) distilled from the lab notes, producing educational [Youtube videos](https://www.youtube.com/@ziptieai), and publishing structured articles and research insights through blogs and [Substack](https://substack.com/@ziptieai).
-------
(1) [Study](https://github.com/terrytaylorbonn/auxdrone/wiki/Author's-AI-focus) robotics/AI at a university, (2) write a few [books about AI](AI-books) (distilled from the docx [lab notes](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)), (3) make [Youtube videos](https://www.youtube.com/@ziptieai), and (4) create substack [blogs](https://substack.com/@ziptieai). <br> <img width="80" height="80" alt="image" src="https://github.com/user-attachments/assets/d8c567a3-f4a8-4a9a-b9b3-9fe5a7f26f15" />
--------------------------------------------------------------------------------------------------------------------  -->

<br><br>

*Note: "Aux" or "Auxdrone" appears in various URLs in this Wiki. "Aux" is part of the name of an NGO I was working with that was active in Ukraine building drones.*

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
