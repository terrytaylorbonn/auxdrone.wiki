Documentation is a critical part of this project. I use the following doc tools:

### .docx (MS Word docs)

I started on this project by doing any Youtube examples I could find that worked. I was careful to document the key parts of the examples as best I could. The resulting docs are messy, but the important stuff is there. 

MS Word is simply the best tool for such a job. Trying to manage such docs on Gitbook or wiki would be impossible. I did have to use Libre Office on Linux, which slowed down my progress significantly. 

### Google drive

Git was designed to manage simple text files (code source files) and to be able to backtrack to a known working version of the code. .docx files are binary, so even the smallest change means the whole file changes. And there is no need to track all the versions. What you type in is not going to cause MS Word to crash and not work anymore. Docs are not code and Git is not the tool to manage doc versions. But I might eventually move the .docs files to Github after the content has stabilized. 

Gdrive is simple and gets the job done. And its easy to access while on Windows, Ubuntu, Jetson Nano OS, or PI4 Raspbian. Inevitably, the more complicated the doc tools become, the more inaccurate and out-of-date the docs become.  

### Git wiki

I first started putting this wiki content on the "new" (redesigned) Gitbook. But Gitbook at some point stopped syncing to Github. I tried everything but no luck. Gitbook also had a 5-10 sec delay when opening/saving pages (Git wiki < 1 sec) . There are other tools, but you end up spending a lot of time on installation, formatting and maintenance (assuming they work reliably; in 2023 I had to use Archbee, an unusable GitBook clone that was probably the most bug-ridden doc software I had ever used). Git wiki is simple, reliable, and gets the job done. 

Note that if I change one letter on a wiki page, then Git does a commit and creates a new revision. There is no simple versioning system (Git is designed for code, not docs).
