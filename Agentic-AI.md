26.0220 just thinking..... (P = phase as shown on main wiki page) 

This phase 3b will be focused on agentic AI (what I jokingly refer to as eRobotic AI). My thinking:

- 1 no agent in P1 (the CNN just spits out whatever you input).. just a barebones UFA
- 2 agents are used in P2 and P3 (internal to LLM and optionally externally).
- 3 in P2/P3 LLMs and JEPA the iAgent (CPU) builds conversations, manages history, etc. The UFA (NN in GPU) can only spit out tokens that correspond to the tokens for the input (just like CNN with images).
- 4 P3b "agentic AI" is all the rage nowadays. And for good reason. I name it "eRobotic" = electronic robotic... (just thinking out loud)... the idea is that this is very much like P3 robotics. 
  - 4.1 just like with P3, you want to operate on an external world (for P3b = electronic deterministic)
  - 4.2 the world that you will operate on is very unforgiving
    - in P3 you could not allow the robot to damage or injure physical objects
    - in P3b must avoid damage to binary deterministic objects (DBs, OSs, avoid misuse of APIs, etc)
  - 4.3 PROBLEM: you are dependent on a UFA in P3 (and P3b). unreliable, dangerous...
    - almost any human can be certified to operate dangerous machinery (cars, planes, etc)
    - NO UFA has been certified (governments are bending safety rules for Tesla FSD, Waymo, etc)
    - all traffic rules, infrastructure, are designed for human thought patterns, speeds, etc. 
  - 4.4 SOLUTION: HUMAN MUST BE IN THE LOOP TO VERIFY
    - its ok for UFA to assist (drive assist, search engines, medical imagery analysis (note that JEPA does not even attempt at this point to do anything like surgery; its first applications will be medical analysis)
    - indeed, many of the claimed robotic performances are fake (humans are secretly controlling; Waymo monitoring drivers, humanoids being remotely contolled, etc)
    - but never in critical situations (FSD, medical surgery)
- 5 P3b EXAMPLE: for Fury Orchestrator example below, 
  - human is always in the loop before strike 
  - UFA will NEVER be involved in directly in deadly action commands (I am almost certain of this)

This is just my thinking... trying to put together a big conceptual picture here.

The following shows the conceptual progression.

### P1 CNNs
- (1) A human, script, or camera sends image/video to CNN.
- (2) CNN returns classification.

<img width="392" height="123" alt="image" src="https://github.com/user-attachments/assets/4bc3cb41-0819-437f-b69c-490f2f4000c4" />

### P2 LLMS
- (1) Human (via browser chat) or script sends prompt / receives response.
- (2a) NN adds a token to response and loops again.
- (2b) Word / response sent back human/script.

<img width="556" height="130" alt="image" src="https://github.com/user-attachments/assets/22833ab1-6b2e-442c-99e5-f5495e10cc83" />

### P3 Robotic AI 
- (1a) Human (text/audio) or script sends commands.
- (1b) Camera input. 
- (2) Robotic AI agent works with UFAs (CNN, ViT, JEPA) or deterministic (Kalmman) to determine state, belief, etc.
- (3) Robot controller gets intel from Agent and commands actuators.

<img width="718" height="131" alt="image" src="https://github.com/user-attachments/assets/3ae5a5a5-abec-478a-822b-adc86c7b5dcb" />

### P3b eRobotic ("agentic") AI
This is the  
- (1) xxxxxxxxxxx.
- (2) xxxxxxxxxxxxxxx.

<img width="541" height="116" alt="image" src="https://github.com/user-attachments/assets/7c28d3ea-a685-47f4-9b6b-81c822d2086a" />

### P3b (example) Fury orchestrator 
- (1) xxxxxxxxxxx.
- (2) xxxxxxxxxxxxxxx.


