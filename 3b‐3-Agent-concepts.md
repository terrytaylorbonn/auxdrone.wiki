26.0317 [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)

Main concepts (P3b as an evolution of phases 1,2,3)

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
- 4 P3b EXAMPLE: for Fury Orchestrator example below, 
  - human is always in the loop before strike 
  - UFA will NEVER be involved in directly in deadly action commands (I am almost certain of this)

This is just my thinking... trying to put together a big conceptual picture here.

<br/>

## 2 Diagrams, details



### P1 Drone AI (CNNs)
NOTE: A drone is like an airliner: It flies in a very forgiving environment. So you have flight plans, auto-pilot, etc as long as your sensors are good. So the only AI for (my) drones is CNNs (object recognition).
- (1) A human, script, or camera sends image/video to CNN.
- (2) CNN returns classification.

<img width="392" height="123" alt="image" src="https://github.com/user-attachments/assets/4bc3cb41-0819-437f-b69c-490f2f4000c4" />



### P2 LLMs
A very forgiving environment for AI like for airliners and drones. Errors in chats dont cause big problems, so this AI took off quickly. Problem is, many assumed that this meant that robotic AI was also going to take off quickly.
- (1) Human (via browser chat) or script sends prompt / receives response.
- (2a) NN adds a token to response and loops again.
- (2b) Word / response sent back human/script.

<img width="556" height="130" alt="image" src="https://github.com/user-attachments/assets/22833ab1-6b2e-442c-99e5-f5495e10cc83" />



### P3 Robotic AI 
This where the AI rubber (ducky) hits the road (reality; the school of hard knocks). 
- (1a) Human (text/audio) or script sends commands.
- (1b) Camera input. 
- (2) Robotic AI agent works with UFAs (CNN, ViT, JEPA) or deterministic (Kalmman) to determine state, belief, etc.
- (3) Robot controller gets intel from Agent and commands actuators.

The problem with AI and robots (with arms or "self-driving" cars) is that AI UFAs are not up to the task. I dont see JEPA changing this (JEPA will still use UFAs are far as I understand).

<img width="718" height="131" alt="image" src="https://github.com/user-attachments/assets/3ae5a5a5-abec-478a-822b-adc86c7b5dcb" />

### P3b eRobotic ("agentic") AI
I think this is the most common situation when people talk about agentic AI. 
- (1) The human or script interacts with the agent.
- (2) The agent has the traditional coded logic for interacting with human and NN UFA, for constructing conversations and managing memory, etc. 
- (2a) Agent searches for data via info APIs (DBs, etc).
- (2b) Agent executes APIs that modify things (the dangerous part).

<img width="534" height="113" alt="image" src="https://github.com/user-attachments/assets/575e8a98-8b98-4003-bda8-05e81aaf37c2" />



### P3b (example) Fury orchestrator 
I would classify this as an eRobotic AI that
- Can make mistakes. This means that even if its not perfect, its still a viable product (EXCEPT for non-nuclear forces). The business case here is war. And in war there are mistakes, friendly fire, etc. The main point is: Would this system improve the survival of friendly forces and the destruction of hostile forces?
- Must be constantly under human observation (just like driving a Tesla). You cannot allow it to unsupervised like an airliner copilot.

It will directly be responsible for commands sent to weapons API (so its critical infrastucture such as databases, etc). 

The following is just a wild guess at to how this is supposed to work.
- (1) Central command monitors intel. 
- (2) Central command sends request to AI (secure foundational model) for battle plan (or maybe field command first sends suggested operation to central).
- (3) AI model/agent works with central/field command to to create plan.
- (4) **Human (field or central command) presses the red button to execute strike.**
- (5) C2 sends commands to weapons APIs.

What I wrote above is some wild guess. The only things that I sure about
- The Fury Agent is a CPU based serial processing script / code.
- The NN (UFA) is a foundation model for this battlefield scenario. THIS (along with the agent) IS THE KEY COMPONENT. 
- A human will press a button (not a voice single) to initial battle (and to modify/stop). A human must always be in control, just like in a Tesla.

It has to be something like this because of the 
- Inherent limitations of UFA-based "AI"
- The nature of battle

<img width="548" height="190" alt="image" src="https://github.com/user-attachments/assets/aaa0ca34-fbe1-49c3-88bb-911a5169b215" />

Really nice screenshot below. I would image this is not from a working system. In any case, the most important thing would be the performance of the UFA and the agent.

https://www.linkedin.com/posts/colby-adcock-277ab42a_today-i-am-extremely-proud-to-introduce-the-activity-7429976554593648640-pkCj

<img width="484" height="302" alt="image" src="https://github.com/user-attachments/assets/4a1afbdd-ec16-4a4c-a6c2-67c2ff22efa0" />

<br/>
<br/>


