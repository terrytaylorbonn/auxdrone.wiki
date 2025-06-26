25.0625 [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), [Git](https://github.com/terrytaylorbonn?tab=repositories)

## For details 

see: [#499_BBB_AI_API_deployments_devplan_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

![image](https://github.com/user-attachments/assets/227aa5b8-de89-48bf-96cb-2b2ba8e94a0d)



<br/>



## A1-3 [Agent local](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%903-Agent-local) (any code that calls LLM api) running locally

The browser is good for chatting.
but usually you need workflows, loops, etc.
So python script called the agent (runing locally at first, maybe deployed remotely later).

UI connects to agent.


![image](https://github.com/user-attachments/assets/a917e9a2-c96f-4a83-894f-fd83d101247c)

<br/>


## A1-3b Model API debug (langfuse, etc)


Need a way to record the messages being sent between the agent and the model,
in order to fix any errors in the agent code.

![image](https://github.com/user-attachments/assets/a563d5dd-6a97-453f-8250-826a10890a5a)



<br/>


## A1-5 [Agent deploy](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%905-Agent-deploy) (calls remote model; RISKS: tokens deployed)

Render: Use IP to control access. Deploy agent. RISKS: tokens deployed. Calls remote model.

![image](https://github.com/user-attachments/assets/23fde633-d0c8-4645-be0e-f562ec467762)

<br/>