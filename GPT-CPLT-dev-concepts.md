25.0720 [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), [Git](https://github.com/terrytaylorbonn?tab=repositories)

<br/>

See [#405_openwebui_llama.cpp_mistral-7b-local_GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) as an example.

The following wiki pages list the details of test hackathons for
- 3.0 [Model/UI stacks](https://github.com/terrytaylorbonn/auxdrone/wiki/Model-UI-stacks) (green/blue)
- 3.1 [LLM stacks](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-stacks-%5C-3.1-Hackathons-for-LLM-stacks) (orange/blue)
- 3.2 [Applications](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-stacks-%5C-3.2-Hackathons-for-applications) (everything)

<img width="344" height="203" alt="image" src="https://github.com/user-attachments/assets/b3563c24-ba60-48ab-90f0-58ef4705f8b9" />


<!-- - 3.3 [Other](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-stacks-%5C-3.3-Hackathons-other) (Git, etc) -->

<br/>

-----

<br/>

## Hackathon concepts 
The rest of this wiki page describes the core concepts (from my perspective) of AI stack "hackathons" (or "sprints") using primarily ChatGPT/Copilot. 

1. Goals
1. Workflow diagram
1. Avoiding AI wild goose chases
1. Whats next (deep dive / converting the docx lab notes into user docs)?

<br/>

### 1 Goals
- 0 to HERO demos, from scratch, using primarily GPT/Copilot.
- Explore agent topics like HD partitions, docker config, WIN11/WSL2, GPU config, etc.

<br/> 

### 2 Diagram of general workflow

The diagram below summarizes the workflows when you use ChatGPT, Copilot, etc to create an examples of an AI stack type. An example of each step follows the diagram.

![image](https://github.com/user-attachments/assets/5f5c14bb-eb4d-46da-af8d-15205a8d8707)

<br/>
 
### 3 Avoiding AI wild goose chases 

If AI tools were truly intelligent, they would verify what they are telling you beforehand. But they don't (at least not always). For an example of typical GPT wild gooses chases, see [#410](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO).

![image](https://github.com/user-attachments/assets/3dd8542f-b2d4-439c-bbbd-77c67b8b60e3)

If you look through the section shown above, you will notice a pattern. 
- GPT gives specific directions
- Errors occur
- You tell GPT about the errors
- GPT searches for answers to the errors
- GPT cleverly packages the response in the style "yes, of course, thats right, you need to do this..."
- And the cycle repeats.

I say "cleverly" above because takes a while to get an feeling of how the binary machine (GPT) is programmed to take advantage of normal human interaction habits. Rather than saying "My sources of info were incomplete, and I did not verify that they are correct; thank you for testing this out, and here is my best guess for what to do next based on what info I could scrape human writers in the internet", GPT will reply "Yes, of course, you are right...". In the example from #410, it turns out that the configuration I wanted to create is not possible. GPT informed me of this conclusions only after half a day spent in a rabbit hole.

<br/>


### 4 Whats next (deep dive / converting the docx lab notes into user docs)?

- After a hackathon, ["deep dive"](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-stacks-%5C-4-Deep-dive) into certain topics. 
- Create user docs from the lab notes (created in step 5 in the flowchart above or in a deep dive) for
  - Publishing to a website (see 5 [Published docs](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-stacks-%5C-5-Published-docs) (web-based))
  - AI LLMs to scrape (see 6 [Scraped docs](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-stacks-%5C-6-Scraped-docs) (LLM-based))

![image](https://github.com/user-attachments/assets/69161357-5e02-4927-8fd3-b181969daef5)














<br/>

<!--  ==========================================================================================
=====================================================================================
Section 5 [AI stack docs](https://github.com/terrytaylorbonn/auxdrone/wiki/A2-AI-stack-docs) (DRAFT) talks about the details. Section 5 focuses on AI docs for AI stacks, but in the future the doc focus will be AI-based docs for all types of products. 
-->


<!--

## 7 The AI doc paradigm will create many jobs for creators of useful tech content

This will be a huge leap forward for making products easier to use and create a lot of job opportunities for tech writers who focus on creating useful tech instructions (what AI can not do itself). AI will take care of 
- Content presentation
- Formatting and grammar (writers whose focus is on grammar (such as the [Chicago comma](https://en.wikipedia.org/wiki/Serial_comma)) will be replaced by AI's built-in grammar tools)

 
<br/>




- 3.0 [Avoiding wild goose chases](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-stacks-%5C-3.0-Avoiding-wild-goose-chases)
- #410_(BINGO)_mistral7b_lmstudio(ollamaFAIL)_pydanticAI_GPT_v02_25.0613.docx
- #406_(BINGO)\_llama-cpp-python_GPT_
- #405_(BINGO)_openwebui_llama.cpp_mistral-7b-local_GPT_v04_25.0612 (1)
- #404_(OK)_ollama_GPT_v02_25.0609
- #403_(OK)_devstral_lms_openai-api_GPT_v01_25.0608
- #393_A1c_GPT_HACKS_0_hf_distilbert_pydantic_swag_GPT_v04_25.0602 (partitions, etc)
- #394_A1c_GPT_HACKS_1_reasoning_(docker)_v02_25.0602.docx
- (JUNK) #494_HACKS_v01_25.0409 
-->
<!--

1. **The AI doc paradigm will create many jobs for creators of useful tech content**

## 2 Avoiding wild goose chases

GPT is great, no doubt, in helping to [formulate and reach goals](https://github.com/terrytaylorbonn/auxdrone/wiki/GPT-feedback-sections-3-and-4). But it's sometimes not that simple. The substack article will explain.

Working draft of substack article ... see [#411](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) first chapter.


## 2 Temporary focus for summer 2025

The current focus is on creating local models that I can use in late summer while I am in mainland China (internet access to required tools may not work). I need AI stacks that do not require an internet connection.

<br/> 


## 4 If AI tools were intelligent, they would verify what they are telling you beforehand

See 3.0 [Avoiding wild goose chases](https://github.com/terrytaylorbonn/auxdrone/wiki/Avoiding-GPT-wild-goose-chases) for more details.

The intelligent AI machine would (at computer speed) verify instructions themselves. But AI tools are totally incapable of doing this (and AI gurus like Sam Altman are well aware of this). So you must learn techniques to extract the maximum usefulness from these (dumb, binary) machines. 



<br/>

-->
