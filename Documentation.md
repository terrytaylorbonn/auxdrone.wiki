Documentation is a critical part of this project. 

- This Git wiki provides a simple overview. 
- Google drive (link below) contains all microsoft word docs (docx).
- The .docx files contain my detailed testing notes. 

The above simple method avoids confusion and mistakes.


**How not to do things (Git/Youtube)** 

When you use Git/Youtube, mistakes happen (Github/Youtube are OK for general stuff, but not for step-by-step source of truth). For example, the IQ content is simply amazing. But the content is delivered using
- youtube videos
- github pages
- github code

There's a few problems with doing things this way (sorry, I know everyone does it this way, Git does everything perfectly... but Git was designed to manage code, docs != code... ).  For example: 
- When I first went through this tutorial, I hit a roadblock halfway through. What happened? IQ used Git to store sample code (rather than just pasting in a word file like I do). Problem is, toward the end of the tutorial series changes were made to that code (a big config file for Gazebo). And stored in Git. So for anyone doing the tutorial, the first time you clone for that example guess what? you have a huge gazebo config file missing a few critical lines, and "BOOM" it does not work. Cost me days of work. 
- IQ says to do a Git pull to get the latest code example for lesson 22. Such a pull destroys the code you created in previous examples. You are not even sure what all the changes might be. This is not how you do tutorials. 
- I ran into mistakes in the IQ docs several times, showstoppers, but no one in the youtube channel made a comment about the error. Did anyone, a single person, do the entire series like I did (probably not)?
- My word files steps are numbered. Numbering things just makes sense. IQ does not number steps (why!! probably because the author is already overloaded working with Git while doing examples). Result: You miss critical steps.
- My source of truth are my word files. I update them constantly. I use them to redo examples. Authors that use Github inevitably get overloaded with the complexity, and their docs get outdated.  
- Youtube videos are great.. but they, like Git, get outdated. Too much trouble to redo, to update. 
- FINALLY.. this is important. I try to put full code examples / terminal outputs inline in the word docs. And I keep dated old versions (24.0211 = 2024 feb 11, 1214 = (2023) dec 14) of test documentation. Sometimes you need to backtrack and check some details, and in such a word file you have complete record. If a code section is super long, then JUST USE THE NAVIGATION on the left. 

    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/97db1c8b-983b-4cd6-98ab-afb8dfef7648)

When I do document tutorials my primitive way, I don't obey the status quo, but I also run into far fewer problems, and my docs are very useful.