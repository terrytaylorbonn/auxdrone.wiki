25.0625 [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), [Git](https://github.com/terrytaylorbonn?tab=repositories)


## For details 

see: [#499_BBB_AI_API_deployments_devplan_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

![image](https://github.com/user-attachments/assets/78cfecb5-ec1f-4540-affc-b966078d6af8)



<br/>

## A1-1 [LLMs build](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%901-LLMs-build)

Code from scratch. Very low level demos 
to learn the core stuff about weights, models, etc.. its missing the glue logic and size, both important for real world models.

![image](https://github.com/user-attachments/assets/e2474d4c-a0af-4af0-bd27-39fbae2cd1a6)

<br/>

## A1-1b wrap the token generator

(full LLM) (OUT OF SCOPE)

external apps cant working with a bare token generator.
so have to add lots of “glue logic”, that 
- controls the token generator, inputs
- reformats outputs
- enables contact with outside world (API that openAI APIs can converse with, etc)
- provides the simulated human conversational partner functionality

But this is really complex. So not something even attempted in the AI sandbox.

![image](https://github.com/user-attachments/assets/455bf7bd-651a-4395-a064-741ea1797f4a)

<br/>

## A1-1nv LOCAL MODEL

(Ollama, auto-download, Nvidia drivers setup) 

<br/>

## A1-1c UI (to model local or remote)

Instead usually use either 
- remote model (chatGPT, etc) or 
- imported local model (from HF, running in Ollama (??) ) 

![image](https://github.com/user-attachments/assets/257962ed-b311-41a1-ae39-216284de7bfa)

<br/>

## A1-2 [LLM fork/train/fine-tune](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%902-LLMs-train-fine%E2%80%90tune) (was LLMs)

IF the model requires customization, then train and/or fine tune own model.
for example:
1 fork a model on HF
2 train / fine-tum

![image](https://github.com/user-attachments/assets/a6b0cfef-5f63-475d-a3e7-7d3c9a4e8d02)

<br/>

## A1-6 [Model deploy](https://github.com/terrytaylorbonn/auxdrone/wiki/A1%E2%80%906-Model-deploy)

How to control? Safe if HF is not CC account? Deploy model. Model can now be hijacked? 
3 push to HF
4 use the model remotely

![image](https://github.com/user-attachments/assets/70efbc6e-417b-44f1-b631-fbd9bd31cc3b)

<br/>
