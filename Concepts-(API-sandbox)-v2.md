25.0225 (0214 reorg) [(Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

# Non-stack doc deployments

- [MAIN](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-doc-deployments)
<!-- - [Other](https://github.com/terrytaylorbonn/auxdrone/wiki/Other-doc-deployments) -->


I classify docs as mainly 2 types:
- Stack. stack docs (for example, annotations for swagger doc gen) are part of the code. To modify these docs, you must go through the dev processes.
- Non-stack = all docs that are not part of the MERN code base. This includes web sites, but could also include swagger docs if the actual doc source is a separate JSON file that is not technically part of the codebase.

   ![image](https://github.com/user-attachments/assets/cbfbf2c4-af07-4420-aa8f-abd2347299ad)


<br>

Non-stack docs include
- 1 Web Sites and docs. Non-AI organization and concepts.
- 2 Postman collections, docs (and from similar tools).
- 3 AI reasoning generated. Scrape from Gdrive docx's. Use RAG.
  - Use LLM reasoning to search public and scrape* private text sources.
  - Text/diagrams written by the tech writer, product owner, marketing manager, etc (wiki, Gdrive, API test, web site text). 
- 4 Chat with local or remote model
- 5 Agent / RAG 


Chat with local or remote model
    - RAG + GPT, etc (registered user with key)
    - Copilot-style chat bot using LLM/RAG.
    - Scraped* from phase #2 docs.

![image](https://github.com/user-attachments/assets/10527458-7591-4ed3-bb06-ee8c986aa2ed)


<br>

\* "scrape" = use AI tools to crawl over info sources (planning docs, docx's, lab notes) to collect info.

About using AI: If you automate too much of dev and writing with AI, then you might end up like someone with an AI driven (battery powered) car:
  - You have no control over whats under the hood.
  - Only a real expert can fix anything.
  - The AI may fail (and leave you stranded or worse).

I want to use only as much AI as currently is reasonable (with eyes on the future).



<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>

![image](https://github.com/user-attachments/assets/fa4e994b-943f-4a81-b91c-a44d20c020c1)


