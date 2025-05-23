25.0523 [Doc URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-doc-deployments) [Stack URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Stack-deployments) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)

# A1-3 PRIVATE (test) AI stack deploys

<br>

## References 
 - [#499_AI_API_deployments_devplan_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) (WIP)


<br>

## Concepts  

- LOCAL/REMOTE LLM = brains
- LOCAL Agents bring the deterministic workflow control
  - Agents are many types and complex
  - usually only change API call to connect to model (model is just the "brains"?)
  - agent is probably tightly designed for the RAG, tools, ets
- LOCAL UI is not so important, but put it in here because it will usually connect to agent
- LOCAL 
  - RAG 
  - tools
- REMOTE 
  - MCP to external tools
  - MCP/A2A to other agents 

![image](https://github.com/user-attachments/assets/512d40ce-073a-4542-88cb-a645fa92e41b)

<br>

## Deployment (private) list

- [#380_(OK)\_research_agent_pydanticai_WITTEVEEN_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO). PydanticAI COLAB.
- [#377_()\_examples_PYDANTIC_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)  
- [#373_(OK)\_a2a+mcp_GERMAN_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)  
- [#371_(OK)\_agents_pydanticai_EBBELAAR_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)  
- [#369_()\_ai_cookbook_mcp_EBBELAAR_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO). Excellent demo of MCP. Contains the client side implementation that I having been wanting to implement, but this is the first demo I have found that has the detail I needed.
- [#368_()\_groq_cookbook_GROQ_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO). Going through the Groq cookbook. My lab notes in this doc show that running AI without programming skills isn't going to happen anytime soon.
 
(other)
- #498b_ai_deep_dive_KARPATHY_v09_25.0518.docx ????
- #421_()_platform_docs_OPENAI_v01_25.0120.docx junk?? (assistants)
- #420_()_gemini_api_qs_GOOGLE_v01_25.0120.docx
- #389_()_hugface_demos_GPT_v01_25.0515 9 pages , 7 steps, gradio, inference failed
- (DEPLOY) #385D_(BINGO)_deploy_openai_agents_sdk_GPT_v01_25.0513 (1)


(Local LLM (HugFace))

- #492_hface_course_HFACE_v02_25.0519
- (WSL ok, WIN11 fail) #390_(BINGO)_gpt2_in_wsl2_local_GPT_WITTEVEEN_v03_25.0518.docx


<br><br> 



