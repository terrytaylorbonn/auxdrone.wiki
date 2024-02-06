Documentation is a critical part of this project. I use the following doc tools:

### .docx (MS Word docs)

I started on this project by doing any Youtube examples I could find that worked. I was careful to document the key parts of the examples as best I could. The resulting docs are messy, but the important stuff is there. 

MS Word is simply the best tool for such a job. Trying to manage such docs on Gitbook or wiki would be impossible. I did have to use Libre Office on Linux, which slowed down my progress significantly. 

### Google drive

Git was designed to manage simple text files (code source files) and to be able to backtrack to a known working version of the code. .docx files are binary, so even the smallest change means the whole file changes. And there is no need to track all the versions. What you type in is not going to cause MS Word to crash and not work anymore. Docs are not code and Git is not the tool to manage doc versions. But I might eventually move the .docs files to Github after the content has stabilized. 

Gdrive is simple and gets the job done. And its easy to access while on Windows, Ubuntu, Jetson Nano OS, or PI4 Raspbian. Inevitably, the more complicated the doc tools become, the more inaccurate and out-of-date the docs become.  

### Git wiki

Git wiki is simple, reliable, and gets the job done. There are other tools, but you end up spending a lot of time on installation, formatting and maintenance (assuming they work reliably). My original plan was to use Gitbook, but the 5-10 sec delay when opening/saving pages was not acceptable (Git wiki < 1 sec). 

Note that if I change one letter on a wiki page, then Git does a commit and creates a new revision. There is no simple versioning system (Git is designed for code, not docs).

Update 24.0206: I had actually started using Gitbook for this wiki (you may notice those old pages still in this repository), but ran into some issues with Gitsync (it simple stopped syncing). The following recent webpage from Git confirms that it was probably a GitBook issue (https://www.gitbook.com/blog/new-in-gitbook-ai-writing): "We’ve been working on boosting GitBook’s performance across the board recently, and with this release we’ve made some big improvements to GitHub and GitLab Sync. We’ll be diving into this in more detail with a follow-up post soon, but for now you should notice some nice **increases in both speed and reliability when you sync.** "

What does "increased" reliability for a sync mean? Shouldn't that work flawlessly? I will stick with Git wiki for now.
