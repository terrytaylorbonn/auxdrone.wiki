25.0709 [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), [Git](https://github.com/terrytaylorbonn?tab=repositories)

<br/>


TOC 
- 5.1 Doc delivery ("5 Published" (web) vs "6 Scraped" (LLM-based in-context))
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
  - Delivery = web (5.1)
  - Type = QS (5.2)
  - Content = Prompt workflows (5.3)
-->


<br/>

# 5.1 Doc delivery ("5 Published" (web) vs "6 Scraped" (LLM-based in-context))

**"Published" (see 5.4 doc test example)** means the traditional docs published online (such as docs3.ziptieai.com). Traditional "brick and mortar" docs (mostly website based). You visit them to get what you need. But these docs dont need to be the bloated "brick and mortar" behemoths they once were, because users want to "shop online" for their info needs. Shop online = get the info from an LLM. The web docs will just be directions on workflows: What prompt sequences to ask the LLM.

The LLM side gets its info traditionally by "[scraping docs](https://github.com/terrytaylorbonn/auxdrone/wiki/LLM-stacks-%5C-6-Scraped-docs)", meaning that the docs (info, such as docx files) are scraped from source source (perhaps by bots) and integrated into the LLM knowledge space. That knowledge can then be delivered in response to prompts in context (for example, by Copilot in VSCode). Not brick and mortar, but personalized in-context on-site service. Kind of like how Amazon scrapes all product knowledge, you get an in-context list of your needs by simply entering into the AI tool (Amazon product search). 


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

### Proof of concept for the topics discussed in 5.1-3 
- Doc delivery (5.1) = Published (docs3.ziptieai.com) 
- Published doc type (5.2) = Quick start (for Github CI/CD)
- Published doc content (5.3) = Prompt workflows

### Website
  - [three91-lsfusion-docusaurus.onrender.com/test421ddd](https://three91-lsfusion-docusaurus.onrender.com/test421ddd/) <br/> 
![image](https://github.com/user-attachments/assets/32ec5b98-4a78-4474-aea4-333e66ecca24)

### Supporting docs
- Substack article https://ziptieai.substack.com/p/recent-lessons-learned-about-ai
- [#421_(BINGO)\_git_cicd_GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO). The lab notes for a QS for Github CI/CD using GPT.
- [#422_(BINGO)\_extract_docx_to_markdown_GPT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO). How the content (prompt workflows) were extracted from the lab notes docx into markdown.
- [#414_(BINGO)\_docusaurus_api_prompt_docs_GPT-CPLT_](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) chapters 6,7 (how the markdown was added to the website).

### Basic test workflow: 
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






