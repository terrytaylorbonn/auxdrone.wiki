25.0522 (0508) [Doc URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-doc-deployments) [Stack URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Stack-deployments) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)


Summary 
- Public external access to UI and (possibly) agent/model API
  - Security?
  - Billing?
- deploy model to hugging face, etc
  - Possibly local deploy?
  - without the agent would deploy gradio UI along with model to same place probably
- does the agent have to be deployed to the same place as model? (probably not)
- ORANGE: external (not part of deployment)
- BLUE: MCP/A2A access to external systems

![image](https://github.com/user-attachments/assets/a679e10d-e6aa-493e-82c9-bb41bc40e129)

<!-- 
![image](https://github.com/user-attachments/assets/e91f10fa-d7bd-4536-9428-fbb2f3f04beb)
-->

<br> 

See 
 - [#499_AI_API_deployments_devplan_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) (WIP)


This section lists
- 1 Latest (AI stack) deployments (RENDER)
- 2 Latest (AI stack) localhost test demos

<br> 

# 1 Latest (AI stack) deployments (RENDER)

Demo deployments were created by modifing a Youtube demo as recommended by ChatGPT. 
- Deployment 3 #385D openai_agents_sdk ([Substack article](https://ziptieai.substack.com/p/ai-agent-deployment-demos))
- Deployment 2 #382 pydantic
- Deployment 1 #379 mcp 

Note: Deployments suspended (turned off).


<br>

### Deployment 3 [#385D_(BINGO)\_deploy_openai_agents_sdk_GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) ([Substack article](https://ziptieai.substack.com/p/ai-agent-deployment-demos)) (25.0513)
Not finished yet, but the basics work. 

   ![image](https://github.com/user-attachments/assets/92647ea5-ae98-4df4-bcdc-5b33f14beeb4) <br>
   ![image](https://github.com/user-attachments/assets/72f74c73-f9eb-42d2-9988-1ca70fae58db)

<br>

### Deployment 2 [#382_(BINGO)\_examples_pydantic_render_GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) (25.0508)
   ![image](https://github.com/user-attachments/assets/0e47732d-94df-49ff-a14d-c02e975b9cfc) <br>
   ![image](https://github.com/user-attachments/assets/dc346c10-706a-470e-8256-6f442f2f9a0e)

<br>
 
### Deployment 1 [#379_(OK)\_mc(p)\_render_GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) (25.0508)
   ![image](https://github.com/user-attachments/assets/94a55685-dcc7-4e48-a689-2589605f589f) <br>
   ![image](https://github.com/user-attachments/assets/6a969cb5-d27c-44fe-b28e-74fc8032d56c)

<br>

# 2 Latest (AI stack) localhost test demos

- [#380_(OK)\_research_agent_pydanticai_WITTEVEEN_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO). PydanticAI COLAB.
- [#377_()\_examples_PYDANTIC_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)  
- [#373_(OK)\_a2a+mcp_GERMAN_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)  
- [#371_(OK)\_agents_pydanticai_EBBELAAR_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)  
- [#369_()\_ai_cookbook_mcp_EBBELAAR_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO). Excellent demo of MCP. Contains the client side implementation that I having been wanting to implement, but this is the first demo I have found that has the detail I needed.
- [#368_()\_groq_cookbook_GROQ_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO). Going through the Groq cookbook. My lab notes in this doc show that running AI without programming skills isn't going to happen anytime soon.
 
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

