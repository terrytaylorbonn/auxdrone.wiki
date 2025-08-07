25.0807 (0709) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), [Git](https://github.com/terrytaylorbonn?tab=repositories)


<br/>

25.0717 list
- [#436](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) 25.0807
- [#429](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)
- [#427](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)
- [#426](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)
- [#424](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)
- [#423](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)
- [#422](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)
- [#414](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)



<br/>


**Published docs** are published online to a website. 
- They are traditionally "brick and mortar" docs (you visit them and have to rummage around to find the info you need). 
- But an LLM delivers the info you need in-situ, in-context. You ask a question and get the answer (see [#421_(BINGO)\_git_cicd_GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) for a demo of this for doing basic Github CI/CD workflows).
- Future users will "shop online" (get info from an LLM) for their doc needs (no need for the bloated "brick and mortar" verbose published docs). 
- So published (web) docs will still exist, but they will describe the LLM prompts for workflows (see [three91-lsfusion-docusaurus.onrender.com/test421ddd](https://three91-lsfusion-docusaurus.onrender.com/test421ddd/) for a demo).

See also: 6 [Scraped docs](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-stacks-%5C-6-Scraped-docs) (LLM-based) will describe **(WIP)** the options for getting the detailed workflow info into the LLM space *((1) scraped during model training or (2) made directly available to the LLM via RAG, MCP, etc??)*.



<br/>


TOC 
- 5.2 Published doc types
- 5.3 Published doc content types (specific to LLM apps)
- 5.4 Published doc test (web / QS / prompt workflows") 25.0708
  - Proof of concept for the topics discussed in 5.1-3 
  - Website
  - Supporting docs
  - Basic text workflow
- 5.5 Summary
  - ChatGPT (+ prompt workflows QS webpages) provides the best Getting Started for Github CI/CD
  - The only docs required on a Github CI/CD GS website are the prompt workflows (to ask GPT)
  - Analogy with the Amazon shopping list for drones

<!-- 
# 5.1 Doc delivery ("5 Published" (web) vs "6 Scraped" (LLM-based in-context))
- 5.1 Doc delivery ("5 Published" (web) vs "6 Scraped" (LLM-based in-context))


  - Delivery = web (5.1)
  - Type = QS (5.2)
  - Content = Prompt workflows (5.3)
-->



<br/>

# 5.2 Published doc types
- **Quick starts (see 5.4 doc test example)**
- Getting started 
- Agent API Reference
- Agent Programmers guide

<br/>

# 5.3 Published doc content types (specific to LLM apps)
Probably topics that can not be easily scraped. But you can maybe scrape it all in the near future.
- **Prompt workflow docs (see 5.4 doc test example)**. Basic concept: Published docs focus on the prompt chains needed to accomplish tasks with a AI co-pilot (prompt docs could be extracted from the [lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)). The idea is not to put all the details into a doc, but let the LLM (GPT/CPLT) produce the (in-context and in response to user question) details.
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

# 5.4 Published doc test (web / QS /  prompt workflows") 25.0708

### Proof of concept for  
- Published doc type (5.2) = Quick start (for Github CI/CD)
- Published doc content (5.3) = Prompt workflows

### Website
  - [three91-lsfusion-docusaurus.onrender.com/test421ddd](https://three91-lsfusion-docusaurus.onrender.com/test421ddd/) (docs3.ziptieai.com reroutes to this site)<br/> 
![image](https://github.com/user-attachments/assets/32ec5b98-4a78-4474-aea4-333e66ecca24) 

### Supporting docs
- Substack article https://ziptieai.substack.com/p/recent-lessons-learned-about-ai
- [#421_(BINGO)\_git_cicd_GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO). The lab notes for a QS for Github CI/CD using GPT.
- [#422_(BINGO)\_extract_docx_to_markdown_GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO). How the content (prompt workflows) were extracted from the lab notes docx into markdown.
- [#414_(BINGO)\_docusaurus_api_prompt_docs_GPT-CPLT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) chapters 6,7 (how the markdown was added to the website).

### Basic test workflow
1. Create the prompt workflow doc #422 (from the lab notes doc [#421_(BINGO)\_git_cicd_GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)).
1. Extract **A LIMITED PORTION OF THE CONTENT** (enough for a test) to a markdown file (GPT can not do this directly, but can create the Python script).
1. Ask GPT to add the content to the local website source in VSCode **(GPT made some mistakes, which I had to fix, but I hope that in the near future I can test if GPT can do this correctly with prompts that include directions to avoid these mistakes).**
1. Deploy the latest version to Render (I hope GPT can do such tasks in the future).

<br/>

# 5.5 Summary

### ChatGPT (+ prompt workflows QS webpages) provides the best Getting Started for Github CI/CD

If you are new to Github, and you try to follow the directions on the Github website, then I wish you luck. To me the Github docs have very little use for beginners (they will only confuse you). But with GPT, you can make progress. Fast. **If you know what questions (prompts) to ask!**  


### The only docs required on a Github CI/CD GS website are the prompt workflows (to ask GPT)

I dont know how GPT did it, but I realized that this is how content needs to be delivered in the future. But you will still need a website that describes basic prompt workflows. 

### Analogy with the Amazon shopping list for drones 

Check out the [shopping list](https://github.com/terrytaylorbonn/auxdrone/wiki/Shopping-list) I created for my drones a year ago. Before Amazon, you would have to  
- build the list (much more complicted to find all the parts back then, the alternatives, etc)
- provide contact info for supplier (website, phone)
- review any updates, changes, etc and add to your list
Now you just need Amazon part #s. 

Amazon may not give you step-by-step directions to put all the parts together, but they do provide lots of AI functionality (releated parts, recommended alternatives, etc). Just like it became important to for parts manufacturers to get listed on Amazon and provide all the required info, so it will be for SW docs in the future with AI LLMs.

![image](https://github.com/user-attachments/assets/3aa9529b-a048-400d-922a-ac97116aaa0d)


<br/>






