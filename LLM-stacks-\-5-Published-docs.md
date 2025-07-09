25.0708 [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), [Git](https://github.com/terrytaylorbonn?tab=repositories)

<br/>


TOC 
- 5.0 Published vs "scraped" docs
- 5.1 Traditional documentation deliverables
- 5.2 Documentation topics specific to LLM apps
- 5.3 "QS/GS prompt workflow doc" creation/web-deployment test 25.0708 


<br/>

# 5.0 Published vs "scraped" docs

Basic concept: Published docs focus on the prompt chains needed to accomplish tasks with a AI co-pilot (prompt docs could be extracted from the [lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)). The idea is not to put all the details into a doc, but let the LLM (GPT/CPLT) produce the (in-context and in response to user question) details.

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




# 5.1 Traditional documentation deliverables
- Websites (such as docs3.ziptieai.com)
- **Quick starts / Getting started** **** see 5.3 ****
- Agent 
  - API Reference
  - Programmers guide

<br/>

# 5.2 Documentation topics specific to LLM apps
Probably topics that can not be easily scraped. But you can maybe scrape it all in the near future.
- **Prompt workflow docs** **** see 5.3 ****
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

## 5.3 "QS/GS prompt workflow doc" creation/web-deployment test 25.0708 

This was a proof of concept for the topics discussed in 5.1/5.2 above 
- Published Website content (for docs3.ziptieai.com) (5.0) 
- Quick start (5.1) that describes
- Prompt workflows (5.2)

TOC 
  - 5.3.5 Web-based docs that provide prompts for co-pilot LLMs to do basic target SW workflows
  - 5.3.1 ChatGPT provides the best Getting Started for Github CI/CD
  - 5.3.2 The only docs required on a Github CI/CD GS website are the prompt workflows (to ask GPT)
  - 5.3.3 Analogy with the Amazon shopping list for drones 
  - xxxxxxxxxxxxxxxxxx5.3.4 Published vs "scraped" docs 



<br/>

## 5.3.5 List of docs for Web-based prompt workflow auto-deployment test



Doc list 
- Substack article https://ziptieai.substack.com/p/recent-lessons-learned-about-ai
- [#414_(BINGO)\_docusaurus_api_prompt_docs_GPT-CPLT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)
- Tests
  - [#422_(BINGO)_extract_docx_to_markdown_GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO). The content extracted from #421 for upload to the website.
  - [three91-lsfusion-docusaurus.onrender.com/test421ddd](https://three91-lsfusion-docusaurus.onrender.com/test421ddd/) <br/> 
![image](https://github.com/user-attachments/assets/32ec5b98-4a78-4474-aea4-333e66ecca24)

<br/>



## 5.3.1 ChatGPT provides the best Getting Started for Github CI/CD

If you are new to Github, and you try to follow the directions on the Github website, then I wish you luck. To me personally the Github docs have very little use for beginners (they will only confuse you). But with GPT, you can make progress. Fast. **If you know what questions (prompts) to ask!**  

<br/>



## 5.3.2 The only docs required on a Github CI/CD GS website are the prompt workflows (to ask GPT)

I dont know how GPT did it, but I realized that this is how content needs to be delivered in the future. But you will still need a website that describes basic prompt workflows. So I decided to do a test: 
1. Create the prompt workflow doc #422 (from the lab notes doc [#421_(BINGO)\_git_cicd_GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)).
1. Extract the content to a markdown file (GPT can not do this directly, but can create the Python script).
1. Ask GPT to add the content to the local website source in VSCode **(GPT made some mistakes, which I had to fix, but I hope that in the near future I can test if GPT can do this correctly with prompts that include directions to avoid these mistakes).**
1. Deploy the latest version to Render (I hope GPT can do such tasks in the future).

Thats the basic idea. Remember though, that the text on the website is just a small portion of test text.

<br/>

## 5.3.3 Analogy with the Amazon shopping list for drones 

Check out the [shopping list](https://github.com/terrytaylorbonn/auxdrone/wiki/Shopping-list) I created for my drones a year ago. Before Amazon, you would have to  
- build the list (much more complicted to find all the parts back then, the alternatives, etc)
- provide contact info for supplier (website, phone)
- review any updates, changes, etc and add to your list
Now you just need Amazon part #s. 

Amazon may not give you step-by-step directions to put all the parts together, but they do provide lots of AI functionality (releated parts, recommended alternatives, etc). Just like it became important to for parts manufacturers to get listed on Amazon and provide all the required info, so it will for SW in the future with AI LLMs.

![image](https://github.com/user-attachments/assets/3aa9529b-a048-400d-922a-ac97116aaa0d)


<br/>






