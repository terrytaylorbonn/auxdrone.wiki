25.0115 DRAFT (v1 25.0113) [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)


I'm thinking about making a tutorial series from the API sandbox. 
Creating a series of demos that gradually intro the main topics
(I've done this before for many complicated software projects). 


Such a tutorial series would be a great basis for a school course.
Mainly because of the **"DRILL DOWN" teaching approach**, where the student
- has a clear set of goals,
- gets the whole chain of a demo running ASAP,
- then spends time "drilling down" into the details (while constantly testing, redeploying, over and over).

The following summarizes the drill down approach.

- How traditional videos teach API sandbox topics 
- The problems with the above approach
- How I did the 8 hour Dave video
- My approach:
  - 1 DRILL DOWN
  - 2 Complete GIT code for each chapter
  - 3 [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) docx's as "source of truth"
  - 4 Focus on helping the student explore the ecosystem (to discover what they want to focus on)
  - 5 Student creates own wiki / gdrive / portfolio site 
  - 6 Focus on real-world productivity (teaches latest iteration of code complete ("AI") tools)


<br>

## How traditional videos teach API sandbox topics 

#261 Dave Gray MERN video. 8 hours. This video was not for beginners, but still it shows how all courses (I have seen) are taught.
- ch1-12 spend 7 hours creating a totally complete backend/frontend before even trying to deploy to Render.

<!-- ![image](https://github.com/user-attachments/assets/eb9efc24-da1d-442c-b2eb-5c730644f21b) -->

The problems with the above approach 
- No real-world projects are done that way. You get a minimal skeleton running and test deploy. Then add (drill down) and redploy many times.
- Students want to see that the entire video basics work before investing a week into doing this video.
- For good reason... a video can be outdated, and something does not work. The student is left with a half-completed demo.

How I did the 8 hour Dave video 
- Did the first few hours of video.
- Watched the last 70% of the video 8 hours at 2x playback speed. Noted any config commands required.
- Took the final GIT and got it running, then deployed. 
- Without Copilot/ChatGPT I would not have completed the demo (there were some strange problems, probably because the video was somewhat outdated,  that AI got me through).
- I now have the **OPTION** of going back through and **DRILLING DOWN** into the details. I did not have to spend an entire week to get to this point.

<br>

## My approach: 

### 0 Deploy

- Deploy frontend React to Render 1
- Deploy backend Node/Express to Render 2
- Setup MongoDB

![image](https://github.com/user-attachments/assets/aaeee4e1-45e9-4e99-88e1-5048e16e488d)



### 1 **DRILL DOWN**
The video demo in [#901_GS_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) is not perfect, but better than most. I'd take such demos and modify them:
- Get a minimal app deployed.
- Go back and drill down into the details (and redeploying/testing each time).
- This also requires repeating a lot of steps... good training.

![image](https://github.com/user-attachments/assets/c73799c5-aebc-4d45-9524-0079eb2227ca)

### 2 Complete GIT code for each chapter

Avoid typing along; use code from GIT branches/dirs. Make the final code for each section available (#261 GIT shown below):
- Copy and paste (where appropriate), not endless (error prone) typing. 
- Explain code without typing it out.

![image](https://github.com/user-attachments/assets/482f19f9-050c-4dfa-b978-19a51ce35cbb)

### 3  [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) docx's as "source of truth"

Videos get out of date quickly. #901 is 24 months old, and the Mongo UI has changed significantly since then (quite confusing). Docx's can be easily updated.  

### 4 Focus on helping the student explore the ecosystem (to discover what they want to focus on)

- Help the student quickly get basic hands-on experience so that student can do Youtube videos.
- Describe (in a very structured way) the big-picture ecosystem.
- Recommend Youtube videos for that ecosystem.  


### 5 Student creates own wiki / gdrive / portfolio site 

Always save your work, always have a plan. Lose nothing. Be able to go back to anything done in the past. Focus, focus, focus.

### 6 Focus on real-world productivity

Learn how to  
- Work independently (that means fluency with the latest iteration of code complete and search ("AI") tools).
- Get that first job. 

The best approach is top-down learning.
- First high level (deployments, CI/CD, GIT, APIs, Postman, VSC, etc etc)
- Teach the low-level piecemeal, as it is encountered/required.

In other words, on day 1 start a demo focusing on the minimum required to make a minimal MERN deployment, not on "what is a tuple". 




<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>

--------------

# Notes

I'd reinterpret some common concepts. For example: An detailed explanation (draft) of an MVC implementation example that explains the confusing terminology (see #901 for details). 

![image](https://github.com/user-attachments/assets/5dbac386-1ef4-4a30-ac4b-c95310e30fc2)


Backend Developer Roadmap 2025: The Complete Guide [Hayk Simonyan](https://www.youtube.com/@hayk.simonyan)
https://www.youtube.com/watch?v=I-dwsMkIYDo

![image](https://github.com/user-attachments/assets/ec7bdbb3-662a-48ee-a78f-76cc46607063)

Session Vs JWT: The Differences You May Not Know!

[ByteByteGo](https://www.youtube.com/@ByteByteGo)

20 System Design Concepts Explained in 10 Minutes

https://www.youtube.com/watch?v=i53Gi_K3o7I

[NeetCode](https://www.youtube.com/@NeetCode)


https://www.youtube.com/watch?v=fyTxwIa-1U0

systems design

https://www.youtube.com/watch?v=F2FmTdLtb_4


Top 6 Most Popular API Architecture Styles [ByteByteGo](https://www.youtube.com/@ByteByteGo)
https://www.youtube.com/watch?v=4vLxWqE94l4

Front-end web development is changing, quickly [Fireship](https://www.youtube.com/@Fireship)
https://www.youtube.com/watch?v=TBIjgBVFjVI

<!-- 
I would teach all of this in a unique way that I have not seen anywhere else. Some aspects:
- DO the most basic examples, then explain the concepts, how it fits into big picture.
- list good videos that already exist... dont try to reinvent the wheel.
  - one of the most difficult parts for a newbie is finding the best video demos (that are not outdated)
- list my .docx's that that are updated... videos get outdated and not renewed.. thats why i like the docxs
-->