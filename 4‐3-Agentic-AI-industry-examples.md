26.0411 (0317) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)

### This page is basically my notes 

<br>

# Palantir

26.0411 https://youtu.be/tao-L5N0m6o?t=605

<img width="312" height="220" alt="image" src="https://github.com/user-attachments/assets/451ec66f-9ee3-4bae-93a3-2491463d31b8" /> <br>

<br>


https://www.youtube.com/@webb8020 (Webb videos)


Best partner Youtube video ["The Era of AI Warfare Begins"](https://www.youtube.com/watch?v=LAKY3Ewb3M0): "What would the world be like if the outcome of war no longer depended on the number of tanks, but on the speed of algorithm iteration? This video takes you behind the scenes to uncover the truth behind Operation Fury, the epic operation that shocked the world in 2026. We will dissect the Silicon Valley kill chain comprised of Palantir, OpenAI, SpaceX, and Anduril, to see how AI can compress 100 days of work into 90 minutes and complete global cross-domain command synchronization within 200 milliseconds. When Silicon Valley's "software thinking" collides with the steel behemoth of the Pentagon, this ultimate game of technological sovereignty, ethical red lines, and geopolitics officially ushers in a chaotic era where algorithms define power.


## AI OS: Palantir MIL compared to POSIX

GPT likes my analogy. Interesting conversation in [Lab notes docx #600-2 (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO).

<img width="510" height="377" alt="image" src="https://github.com/user-attachments/assets/6d4ce482-2f0e-4ec1-aebf-ae514a35a4df" />


<img width="821" height="218" alt="image" src="https://github.com/user-attachments/assets/c148ceec-897e-4e42-959f-9244b75ec745" />


## how it works, why it works. Model independence. The ultimate AI agents. 

The key: ontology. Since the UFA is an approximator, we lessen the chance of errors by limiting the world view. We make reality more granular. https://www.supplychaintoday.com/palantir-ontology-overview/

https://lnkd.in/gbVmQ-Ck. "Two operations in early 2026 shocked global military experts: the Caracas raid and Operation Epic Fury. This was not only a victory for AI, but also a complete rewriting of the rules of warfare. But you may not know that behind this AI war, the real winner wasn't OpenAI or Anthropic, the developers of the models, but the mysterious company that provided the underlying "skeleton"—Palantir."  https://www.linkedin.com/posts/activity-7436522849521115137-WpNX

<img width="705" height="157" alt="image" src="https://github.com/user-attachments/assets/f23be520-11cd-4ddc-acf6-77a97fef1f0c" />

<img width="390" height="190" alt="image" src="https://github.com/user-attachments/assets/50bd5779-a474-4eef-a958-40644b5f7639" />

<img width="408" height="225" alt="image" src="https://github.com/user-attachments/assets/fb74800e-6fc1-4214-85c5-cfabf4533efc" />


<br>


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



### Colby Adcock description (from the LinkedIN post; and my comments)

Just like AI agents are transforming the digital world, Fury Orchestrator brings that same agentic intelligence into the physical world for the U.S. warfighter. **ME: AI agents only simulate intelligence. Based on UFAs. That is a CRITICAL distinction.**

It is the first agentic system that can take a commander’s high-level mission intent, spoken or typed in natural language, and turn it into coordinated autonomous action across a mixed fleet of unmanned assets. **ME: This will be very effective. It is not deterministic, but does not have to be. The main thing is it will get a very good solution (in much shorter time than a human could), and CAN MASSIVELY SCALE).**

The following is a fully autonomous demo mission using AI agents at our proving grounds. We task Fury Orchestrator to use available unmanned assets (i.e. an unmanned ground vehicle and 2 one way attack drones) to find, fix, and destroy an enemy truck. **ME: What the AI will return is what it has been "trained" on. So this will require a "foundational" model (a custom made model) for warfighting.**

This whole mission was done handsfree using commander intent and AI agents, with human operators kept in the loop strictly for safety supervision. Important to note this was not pre-programmed conditional logic or decision trees, it was dynamic translation of mission intent into autonomous action. **ME: If you are using an LLM, you are dependent upon the LLM understanding you. The human operator in any case will ALWAYS press some red button for instigate attack. You will NEVER do this with voice commands.**

Here is how it works at a high level:

A commander gives an objective through our command & control (C2) interface. From there:

1/ Fury builds a mission plan and submits it for human approval

2/ Once approved, Fury translates intent into structured instructions native to each vehicle’s API

3/ Fury monitors telemetry, video, C2 data, and each agents system reasoning to maintain a live common operational picture

4/ And when conditions change, it dynamically re-tasks assets in real time. **ME: But this will have to be closely monitored by humans.** 

Fury Orchestrator acts as an AI interoperability layer, bridging the gap between C2 systems and unmanned assets, without modifying their underlying control stacks. The result is one software layer that can command fleets of heterogeneous robotic systems

It keeps the human at the center, but enables one operator to direct coordinated mass across autonomous systems. **ME: Fury should simply suggest battle plans, and modifications; A human is SURELY ALWAYS IN COMMAND... just like anyone in a Tesla.**


*[Jobs](https://github.com/terrytaylorbonn/auxdrone/wiki/4%E2%80%904-Agentic-AI-jobs)*
