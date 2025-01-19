25.0119 [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)


The following summarizes how to write GS docs the drill down approach.

- How traditional videos teach API sandbox topics 
- My approach


<br>

## How traditional videos teach API sandbox topics 

I recently completed a demo for a 8 hour video series for a MERN stack. The deployment was during the last half hour.

<!-- ![image](https://github.com/user-attachments/assets/eb9efc24-da1d-442c-b2eb-5c730644f21b) -->

The problems with the above approach 
- No real-world projects are done that way. You get a minimal skeleton running and test deploy. Then add (drill down) and redeploy many times.
- Students want to see that the entire video basics work before investing a week into doing the video (outdated videos result in problems that are difficult to solve). 

How I did the 8 hour video 
- Watched the video at 2x playback speed while noting any config commands.
- Took the final GIT and got it running and deployed. 
- Then started drilling down into the details.

<br>

## My approach


#### 1 [Gdrive](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) docx's as "source of truth"

Videos get out of date quickly. Docx's can be easily updated.

#### 2 Complete GIT code for each chapter

- Copy and paste (where appropriate), not endless (error prone) typing. 
- Explain code without typing it out.
- Simple comment out code that is not needed yet.

#### 3 Deploy the code in stages

First deploy the minimal functional code (stage1):
- Deploy frontend React to Render 1
- Deploy backend Node/Express to Render 2
- Setup MongoDB

![image](https://github.com/user-attachments/assets/84fd547c-75b3-429e-b67f-ecf3c17ea5eb)

Then deploy for stage 2, 3, until finished.

#### 4 "Drill down" into the code

Understand the top level, then drill down into the lower levels for the backend (in this example Express, Node, and Mongo)... 

![image](https://github.com/user-attachments/assets/c957e6e1-9c39-443a-b3ef-0aced79b9ed1)

... and the frontend (React).

![image](https://github.com/user-attachments/assets/5307771d-7df7-48f9-9e8e-84aaf4d32c38)

#### 5 Use AI wherever possible


#### 6 Intro the ecosystem

Describe (in a very structured way) the big-picture ecosystem and recommend Youtube authors/videos.

<!-- 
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
-->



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