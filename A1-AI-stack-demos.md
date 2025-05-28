25.0528

Demos classified roughly into 4 groupings:
- Demos full quick
- LLMs, UIs
- Agents, debug
- Tools, RAG, MCP, A2A

This is not so important... the goal is **A1b Deployments** based on these demos. The classification is to get some kind of org.

### Demos full quick
### LLMs, UIs
### Agents, debug
### Tools, RAG, MCP, A2A




- A1-0 [Demos full quick](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%900-Demos-full-quick). Start to finish.
- LLMs, UIs
  - A1-1 [LLMs build](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%901-LLMs-build). Code from scratch.
  - A1-1nv LOCAL MODEL
  - A1-1c UI (to model local or remote)
  - A1-2 [LLM fork/train/fine-tune](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%902-LLMs-train-fine%E2%80%90tune). (was LLMs). Modify real world LLMs.
  - A1-6 [Model deploy](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%906-Model-deploy). How to control? Safe if HF is not CC account?
- Agents, debug
  - A1-3 [Agent local](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%903-Agent-local). Local or remote model.
  - A1-3b Model API debug
  - A1-5 [Agent deploy](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%905-Agent-deploy). Render: Use IP to control access.
- Tools, RAG, MCP, A2A
  - A1-4 [Tools local](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%904-Tools-local). MC no P.
  - A1-4b RAG
  - A1-7 [MCP (protocol)](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%907-MCP-protocol)
  - A1-8 [A2A (protocol)](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%908-A2A-protocol)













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

