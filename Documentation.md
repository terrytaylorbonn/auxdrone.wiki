This page describes the doc tools I am trying out. At the start of any project, I try to make demo doc sites before choosing the tools. They change quickly. Most of the documentation for projects I have worked on the past 8 years have all been confidential and/or for internal use only, so this site is good chance to make something public. 

I have 2 domains that I am using for testing:
  - ziptieai.com
  - ziptieai.org
All of my test notes are in **rtd_v07_24.0305.docx** in [Gdrive](https://drive.google.com/drive/folders/1h17xHDkGVeH9TF8YxUkBFIxQkJAkO1Dv).

The following describes the documentation I am creating (many are draft test docs/websites). 
  - **A. Main content**. This project focuses on very accurate and complete docs that are stored in a googledrive. The wiki provides the big picture overview, and a website will probably be the pretty face of the project.
  - **B. Code/API docs** (just skeleton docs for now). I am exploring some old and new tools (ReadTheDocs, MkDocs, Gitbook, etc). 
  - **C. Code/API sources** (Git, Postman and Swagger). For now the Git is primarily example AI code. Postman and Swagger I will setup later.

*Since this is my personal project, I can publish everything* (the documentation for projects I have worked on the past 8 years have all been confidential and/or for internal use only). My focus is always on technical accuracy and usability. I prefer tools that are simple to use and simply work. In every project I spend a bit of time exploring any new tools, creating demo sites for review and to spark discussions, etc. 

*See the section "Notes" at the end of this wiki for more examples of possible docs tools*. For now I am exploring various new options (the tools are constantly improving).


### A. Main content 
#### 1 [www.ziptieai.org](https://www.ziptieai.org) (domain reserved, will be Jekyll based (Wordpress required $100/year subscription to reroute URL to them)) Main webpage, project overview, etc.

24.0305 11:00 This doesnt look like much, but its the barebones Jekyll setup (chapters 1 and 10 only from https://jekyllrb.com/docs/step-by-step/01-setup/) with Ruby on Windows. 

11:45 Url works on Ubuntu chrome/firefox, on my phones, but still not on win11 (Github's DNS check says all ok.. maybe just need time?)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7186348f-fa97-4a23-9d57-8ff331ba45ca)


#### 2 [This wiki](Wiki-organization) 
Provides a very organized big-picture conceptual intro to AI drones (something that I have not seen elsewhere). I have probably made some mistakes, but with time I will get everything right.
#### 2b [Auxdrone Gitbook](https://auxdrone.gitbook.io/building-the-auxdrone/) (old version, basically mirror of wiki) 
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/c8fbb4bb-99ea-4868-b876-636227464f7b)

#### 3 [Google drive](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm)
Contains step-by-step detailed [documentation](https://github.com/terrytaylorbonn/auxdrone/wiki/Documentation). I am working alone without (human) assistance (AI like google search, StackOverflow, and Youtube make working alone possible), so accurate, useful documentation is a critical part of this project for me.  The .docx files contain detailed instructions (details are everything for this project).
- Steps are auto-numbered in docx's.  
- Source of truth are the docx's. I use/update them constantly. Good search functions, pasting screenshots is easy, etc (better than Github). Youtube videos, like Git, get outdated. Too much trouble to redo, to update. 
- Long terminal outputs in the docx are really helpful sometimes. Word has the great navigation pane, which you can use to "scroll" past a big text section.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4e41394d-e1c6-46f7-b35d-67d5f5e1b364)


### B. Code/API docs (just skeleton docs for now)

#### 4 [docs.ziptieai.com](https://docs.ziptieai.com) (ReadTheDocs/Sphinx) is available (just a few pages of this wiki are there)
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e56486ee-0970-495b-9d7c-9ad985fa8ae9)

#### 5 [Mkdocs example githubpages](https://terrytaylorbonn.github.io/mkdocs-material-youtube-tutorial/) (xxx)
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/c9a40c5f-9f35-45ac-97d9-4f908d65eb02)

https://squidfunk.github.io/mkdocs-material/getting-started/

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ead8ee58-a529-435e-830a-8a03a076ba09)

#### 5b Docusaurus (tried to run on terrytaylorbiz github 24.0304 ... some unresolved problem... this is just localhost)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/09275067-e62b-49d8-805a-0fed0efb4299)


#### 6 [Demo API documentation](https://terrytaylorbonn.gitbook.io/demo-api-documentation/)
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/c07e4f3a-884b-4498-b67d-676aaccdf190)


### C. Code/API sources (Git, Postman and Swagger) 

#### 7 [Git](https://github.com/terrytaylorbonn/ai) (future: Add Persson)
Mostly AI examples. For now drone code code segments are short, nothing fancy, just put in the word docs.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/c8491f9c-e065-4374-9071-7538fb784925)

#### 8 Postman (future)

#### 9 Swagger (future)

https://github.com/squidfunk/mkdocs-material/discussions/3909

https://github.com/blueswen/mkdocs-swagger-ui-tag

https://blueswen.github.io/mkdocs-swagger-ui-tag/pet-store/#markdown

https://docs.scarf.sh/api-v2/ (screenshot below is copied from that URL)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/c5c3bfea-cf18-4e23-b755-6d6570cf087a)

