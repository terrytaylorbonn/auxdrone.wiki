25.0528

<br/>

I created this page on 25.0528. The only deployment is #491. In Jun 25 I will hopefully start modifying some demos to deploy on HuggingFace, Render, etc, wherever possible.

## References 
 - [#499_AI_API_deployments_devplan_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) (WIP)


<br/>


#493_(OK)_agent_deployment_GPT_v01_25.0410

#492_hface_course_HFACE_v04_25.0521 (1)

#491_ai_stack_sentiment_GPT_COPILOT_v05_25.0522 (1)
  
![image](https://github.com/user-attachments/assets/25a8e0b5-51e3-4c9b-ba11-b6abe3556e05)


#425_()_hugging_face_v02_25.0121

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

--------

25.0522 (0508) [Doc URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-doc-deployments) [Stack URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Stack-deployments) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)

# A1-4 PUBLIC AI stack deploys

<br> 

## References 
 - [#499_AI_API_deployments_devplan_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) (WIP)


<br> 





## Deployments (HF, Render, etc)

Overview 
- 4 (ON) #491 (2c.2c) HF Sentiment with Gradio UI
- 3 (XX) #385D openai_agents_sdk ([Substack article](https://ziptieai.substack.com/p/ai-agent-deployment-demos))
- 2 (XX) #382 pydantic
- 1 (XX) #379 mcp 

XX = turned off for security/cost concerns (cost =  has a token (for the LLM) that could incur $ for usage).

<br>

#### 4 #491_ai_stack_sentiment_GPT_COPILOT_v05_25.0522

https://huggingface.co/spaces/terrytaylorbonn/492_opt-sentiment-space 
 
![image](https://github.com/user-attachments/assets/2141317e-f116-48db-a85a-d1276b6cef78)




<br>

#### 3 [#385D_(BINGO)\_deploy_openai_agents_sdk_GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) ([Substack article](https://ziptieai.substack.com/p/ai-agent-deployment-demos)) (25.0513)
Not finished yet, but the basics work. 

   ![image](https://github.com/user-attachments/assets/92647ea5-ae98-4df4-bcdc-5b33f14beeb4) <br>
   ![image](https://github.com/user-attachments/assets/72f74c73-f9eb-42d2-9988-1ca70fae58db)

<br>

#### 2 [#382_(BINGO)\_examples_pydantic_render_GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) (25.0508)
   ![image](https://github.com/user-attachments/assets/0e47732d-94df-49ff-a14d-c02e975b9cfc) <br>
   ![image](https://github.com/user-attachments/assets/dc346c10-706a-470e-8256-6f442f2f9a0e)

<br>
 
#### 1 [#379_(OK)\_mc(p)\_render_GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) (25.0508)
   ![image](https://github.com/user-attachments/assets/94a55685-dcc7-4e48-a689-2589605f589f) <br>
   ![image](https://github.com/user-attachments/assets/6a969cb5-d27c-44fe-b28e-74fc8032d56c)

<br>


<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>









--------------------

# OLD

Latest (AI stack) deployments (on Render; these deployments have been suspended).

- [#382_(BINGO)\_examples_pydantic_render_GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)
- [#379_(OK)\_mc(p)\_render_GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

<br>

There are lots of complete MERN stack deployment demos. But I have found none for AI stack demos. The idea for this section is to gradually 
1. Hack together (with GPT's help) some complete localhost demos.
1. Deploy (on Render). 

<br>

See [#499_AI_API_deployments_devplan_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) for the table that lists all demos (including deployments). 

![image](https://github.com/user-attachments/assets/2f519593-65c3-4b98-8df5-1829305b82bf)

<br><br><br><br>


## Concepts
- Public external access to UI and (possibly) agent/model API
  - **Security**
  - **Billing**
- deploy model to hugging face, etc
  - Possibly local deploy?
  - without the agent would deploy gradio UI along with model to same place probably
- does the agent have to be deployed to the same place as model? (probably not)
- ORANGE: external (not part of deployment)
- BLUE: MCP/A2A access to external systems

![image](https://github.com/user-attachments/assets/243adc69-4c1d-45bf-ab22-f922d457cf4c)


<!-- 
![image](https://github.com/user-attachments/assets/a679e10d-e6aa-493e-82c9-bb41bc40e129)
![image](https://github.com/user-attachments/assets/e91f10fa-d7bd-4536-9428-fbb2f3f04beb)
-->

<br> 


