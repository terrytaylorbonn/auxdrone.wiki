25.0608

# WIKI concepts


<br/>

3 main parts

<br/>

### P1 QS/GS: Youtube demos, deployments, hacking

(IN DIAGRAM BELOW IN RED)


- 1 [Youtube demos](A1-AI-stack-demos). Hands-on demos (that cover the whole gamut) are the essential first step.
- 2 [Youtube demo deployments](A1b-AI-stack-deployments). Choosing a few good demos from the previous goal to embellish and deploy.
- 3 [Hackathons](A1c-ChatGPT-hackathons). Using ChatGPT and Copilot to build from scratch. Deep diving into various side topics (like partitions, WSL2, etc).

<br/>


### P2 BINARY: APIs/Agents (/tools) 

(IN DIAGRAM BELOW IN BLUE)

"BINARY" means that deterministic AI apps need a main binary algorithm that controls execution. Could be a chat UI (with human input steering the activity) or a python script. 

- 4 [APIs](https://github.com/terrytaylorbonn/auxdrone/wiki/APIs). Deep diving into the APIs of "agent frameworks" (HuggingFace, PydanticAI, OpenAI, and Mistral).
  - 4.1 [HF](https://github.com/terrytaylorbonn/auxdrone/wiki/HF-LLM-course)
  - 4.2 [PydanticAI](https://github.com/terrytaylorbonn/auxdrone/wiki/A1d-2-PydanticAI)
  - 4.3 [OpenAI](https://github.com/terrytaylorbonn/auxdrone/wiki/A1d-3-OpenAI-API)
  - 4.4 [Mistral (?)](https://github.com/terrytaylorbonn/auxdrone/wiki/A1d-4-Mistral-API)
- 4b [Agents](https://github.com/terrytaylorbonn/auxdrone/wiki/4b-Agents) 25.0608


<br/>


### P3 AI: LLMs (token-generator + “binary wrapper”) 

(IN DIAGRAM BELOW IN GREEN)

"AI" means  
- probablistic token generators based on trained models that provide the AI functionality.  
- the "binary wrapper" (my term) for the binary logic that surrounds the token generator that
  - controls the chaos of the token generator
  - provides API interface (standard I/Fs like OpenAI) that can be called by agents

See 
- 4c [LLMs](https://github.com/terrytaylorbonn/auxdrone/wiki/4c-LLMs). describes
  - host LLM (lcoal, HF, etc)
  - fine-tune/train LLM
  - build LLM
   

<br/><br/>


![image](https://github.com/user-attachments/assets/6123784c-839c-450c-8355-a03171c539ef)









<br/>