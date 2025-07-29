25.0729 (NEW) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), [Git](https://github.com/terrytaylorbonn?tab=repositories)

<br/>

This section presents a lot of step by step Youtube demos that you can setup and deploy. See docx [#499](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) for planning.

<br/>

Demos are classified groups:
- 3.0a [Full demos](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-stacks-%5C-3-YT-%5C-3.0a-Full-demos) xxx
- 3.0b [Platforms and tools](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-stacks-%5C-3-YT-%5C-3.0b-Platforms-and-tools)
- 3.1 [LLMs](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-stacks-%5C-3-YT-%5C-3.1-LLMs)
- 3.2 [LLM APIs](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-stacks-%5C-3-YT-%5C-3.2-APIs) xxx
- 3.3 [Agents + APIs](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-stacks-%5C-3-YT-%5C-3.3-Agents)
- 3.4 [Human input](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-stacks-%5C-3-YT-%5C-3.4-Human-input) xxx
- 3.5 [Tools, RAG, MCP, A2A](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-stacks-%5C-3-YT-%5C-3.5-External-data)
- 3.6 [Security](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-stacks-%5C-3-YT-%5C-3.6-Security) xxx


<br/> 

<br/>

![image](https://github.com/user-attachments/assets/4c9914d9-4eba-42ff-aed6-02b75d54310a)



<!--

*Diagram of an AI stack*

![image](https://github.com/user-attachments/assets/90b94ec6-acdc-4baf-b737-f5f684f337a3)



<br/>

# 1 Demos full quick
### A1-0 [Demos full quick](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%900-Demos-full-quick). Start to finish. Full demos (usually going quickly through an API).


<br/>

# 2 LLMs, UIs

### A1-1 [LLMs build](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%901-LLMs-build)

Code from scratch. Very low level demos 
to learn the core stuff about weights, models, etc.. its missing the glue logic and size, both important for real world models.

![image](https://github.com/user-attachments/assets/e2474d4c-a0af-4af0-bd27-39fbae2cd1a6)

### A1-1b wrap the token generator

(full LLM) (OUT OF SCOPE)

external apps cant working with a bare token generator.
so have to add lots of “glue logic”, that 
- controls the token generator, inputs
- reformats outputs
- enables contact with outside world (API that openAI APIs can converse with, etc)
- provides the simulated human conversational partner functionality

But this is really complex. So not something even attempted in the AI sandbox.

![image](https://github.com/user-attachments/assets/455bf7bd-651a-4395-a064-741ea1797f4a)



### A1-1nv LOCAL MODEL

(Ollama, auto-download, Nvidia drivers setup) 

### A1-1c UI (to model local or remote)

Instead usually use either 
- remote model (chatGPT, etc) or 
- imported local model (from HF, running in Ollama (??) ) 

![image](https://github.com/user-attachments/assets/257962ed-b311-41a1-ae39-216284de7bfa)


### A1-2 [LLM fork/train/fine-tune](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%902-LLMs-train-fine%E2%80%90tune) (was LLMs)

IF the model requires customization, then train and/or fine tune own model.
for example:
1 fork a model on HF
2 train / fine-tum

![image](https://github.com/user-attachments/assets/a6b0cfef-5f63-475d-a3e7-7d3c9a4e8d02)


### A1-6 [Model deploy](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%906-Model-deploy)

How to control? Safe if HF is not CC account? Deploy model. Model can now be hijacked? 
3 push to HF
4 use the model remotely

![image](https://github.com/user-attachments/assets/70efbc6e-417b-44f1-b631-fbd9bd31cc3b)

<br/>





# 3 Agents, debug

### A1-3 [Agent local](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%903-Agent-local) (any code that calls LLM api) running locally

The browser is good for chatting.
but usually you need workflows, loops, etc.
So python script called the agent (runing locally at first, maybe deployed remotely later).

UI connects to agent.


![image](https://github.com/user-attachments/assets/a917e9a2-c96f-4a83-894f-fd83d101247c)

### A1-3b Model API debug (langfuse, etc)


Need a way to record the messages being sent between the agent and the model,
in order to fix any errors in the agent code.

![image](https://github.com/user-attachments/assets/a563d5dd-6a97-453f-8250-826a10890a5a)



### A1-5 [Agent deploy](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%905-Agent-deploy) (calls remote model; RISKS: tokens deployed)

Render: Use IP to control access. Deploy agent. RISKS: tokens deployed. Calls remote model.

![image](https://github.com/user-attachments/assets/23fde633-d0c8-4645-be0e-f562ec467762)

<br/>






# 4 Tools, RAG, MCP, A2A

### A1-4 [Tools local](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%904-Tools-local)

MC no P. Tools local. No security risks since the token, etc stay local.

![image](https://github.com/user-attachments/assets/4ea0bd5c-6449-43cd-9f0e-977b0334c9db)


### A1-4b RAG

![image](https://github.com/user-attachments/assets/f1b8d95d-5c2c-4b2c-b086-c94735825914)


### A1-7 [MCP (protocol)](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%907-MCP-protocol)

Tokens at risk

![image](https://github.com/user-attachments/assets/83745fd1-e4cc-4ef7-a79c-12484571b392)

### A1-8 [A2A (protocol)](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%908-A2A-protocol)

A2A trusting other agents, vendor lockin (Google).

![image](https://github.com/user-attachments/assets/6d22cdb1-8448-4f0d-b982-ce85f2229cff)
-->

