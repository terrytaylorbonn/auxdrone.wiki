25.0708 [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), [Git](https://github.com/terrytaylorbonn?tab=repositories)

<br/>


TOC 
- 5.0 CONCEPTS 
- 5.0b Analogy with the Amazon shopping list for drones 
- 5.1 Web-based docs that provide prompts for co-pilot LLMs to do basic target SW workflows
- 5.2 Traditional documentation deliverables
- 5.3 Documentation topics specific to LLM apps


<br/>

## 5.0 CONCEPTS 

"Published" means the traditional docs published online. Traditional "brick and mortar" docs (mostly website based). You visit them to get what you need. 

But these docs dont need to be the bloated "brick and mortar" behemoths they once were, because users want to "shop online" for their info needs. Shop online = get the info from an LLM.

-------------

The LLM side gets its info traditionally by "[scraping docs](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-stacks-%5C-6-Scraped-docs) (LLM-based)" (my made-up term), meaning that the docs (info, such as docx files) are scraped from source source (perhaps by bots) and integrated into the LLM knowledge space. That knowledge can then be delivered in response to prompts in context (for example, by Copilot in VSCode). Not brick and mortar, but personalized in-context on-site service.

Kind of like how Amazon scrapes all product knowledge, you get an in-context list of your needs by simply entering into the AI tool (Amazon product search). 

------

SUMMARY: In the future
- Detailed QS/GS product doc content is designed for "scraping" by the LLM. 
- The web docs will just be directions on workflows: WHat prompt sequences to ask the LLM.
In any case, this how I see it possibly developing.

<br/>

## 5.0b Analogy with the Amazon shopping list for drones 

Check out the [shopping list](https://github.com/terrytaylorbonn/auxdrone/wiki/Shopping-list) I created for my drones a year ago. Before Amazon, you would have to  
- build the list (much more complicted to find all the parts back then, the alternatives, etc)
- provide contact info for supplier (website, phone)
- review any updates, changes, etc and add to your list
Now you just need Amazon part #s. 

Amazon may not give you step-by-step directions to put all the parts together, but they do provide lots of AI functionality (releated parts, recommended alternatives, etc). Just like it became important to for parts manufacturers to get listed on Amazon and provide all the required info, so it will for SW in the future with AI LLMs.

![image](https://github.com/user-attachments/assets/3aa9529b-a048-400d-922a-ac97116aaa0d)


<br/>

## 5.1 Web-based docs that provide prompts for co-pilot LLMs to do basic target SW workflows

Basic concept: Published docs focus on the prompt chains needed to accomplish tasks with a AI co-pilot (prompt docs could be extracted from the [lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)). The idea is not to put all the details into a doc, but let the LLM (GPT/CPLT) produce the (in-context and in response to user question) details.

Doc list 
- Substack article https://ziptieai.substack.com/p/recent-lessons-learned-about-ai
- [#414_(BINGO)\_docusaurus_api_prompt_docs_GPT-CPLT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)
- Tests
  - [three91-lsfusion-docusaurus.onrender.com/test421ddd](https://three91-lsfusion-docusaurus.onrender.com/test421ddd/) <br/> 
![image](https://github.com/user-attachments/assets/32ec5b98-4a78-4474-aea4-333e66ecca24)
  - [#422_(BINGO-FAIL)\_docx_to_markdown_CPLT-GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)
  - [#421_EXTRACT_25.0707_git_cicd_GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

<br/>



## 5.2 Traditional documentation deliverables
- Websites (such as docs3.ziptieai.com)
- Quick starts / Getting started
- Agent 
  - API Reference
  - Programmers guide

<br/>

## 5.3 Documentation topics specific to LLM apps
Probably topics that can not be easily scraped.. But you can maybe scrape it all in the near future.
- Workflows
- Prompt docs 
- Local LLM config 
- Security
- Frontends
- Fine-tuning
- Advanced
  - LLM model train/fine-tune
  - LLM runtime (server, inference engine, etc)
    - add model
    - api?
   - runtime types
 
<br/>

