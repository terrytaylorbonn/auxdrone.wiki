ZiptieAI overview
- Sites
- Motivation (for creating ZiptieAI)
- Phases (3 phases of this project)

<br> 

# Sites

There are 4 main sites for the ZiptieAI project:

- **[This wiki](https://github.com/terrytaylorbonn/auxdrone/wiki)**.  The most up-to-date info.
- **[Gdrive](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm)**. Contains the core step-by-step (draft) documents (.docx) that provide the detailed info required to DIY.  
- **[ZiptieAI webpage](https://ziptieai.com/)**. A short overview page.
- **[Docs website](https://docs.ziptieai.com/)**. Drone/AI process documentation site. For now this is just a skeleton site (its out-of-date).

<!-- *A simulated drone with a simulated camera in a simulated world.*

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/05190550-6572-468f-96de-1b2ad15de92e)  
-->

<br> 


# Motivation (for creating ZiptieAI)

Quite simple. I lost my job.


### 1 Original plan: AI focus (career change)

I started out in October 2023 focusing on AI. 

I lost a great job because of DoD experimental mRNA jab rules. I then worked for 2 great companies that hired a new manager to micromanage what I was doing into mediocrity. I had nothing to show for the past few years of employment, because I would not claim the result as my work. 

So I started exploring. After a month I ended up exploring AI. I was impressed with some of the API's that made it possible to "easily" use some very complex algorithms (that worked). 

### 2 AI drones (AI on a ziptie'd quadcopter)

I was in Ukraine in late 2023 and noticed all the drone activity. So I started drone simulation. I assumed the drone building would be the easy part (wrong). Then I could just drop AI components on a drone. And with all the AI drone revolution maybe get a job.



  - **Zip tie**: Front-line Ukrainian soldiers often use zip ties to configure a drone package. My focus is on learning the components (HW and SW) that can quickly be  "ziptied" together for any mission. <br><br> *A zip tie drone on the cover of [The Economist](https://www.economist.com/leaders/2024/02/08/killer-drones-pioneered-in-ukraine-are-the-weapons-of-the-future)*.<br><br>
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/cc9e76ef-51dc-4329-9b4a-17bc3940b1b3) <br><br>
  - **AI**: Lost connection to the drone pilot? Carry on without him. Want to swarm the target? No problem, send an intelligent group of drones to do the job. You implement the AI routines on a companion computer (a PI4/5 or Nvidia Jetson mounted on the drone that sends flight commands to the drone flight controller). <br><br>*Below: AI object recognition running in a simulator (part [1 Total simulation](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-1-Total-simulation) shows how to this step-by-step).*<br><br>
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/88673061-7217-4c55-8f94-13de23110606)


### 3 Not so fast....

But building/flying the drones have taken much longer than expected. And by the end of phase 2 (Sep 2024) I will have been unemployed for a full year. 


The author of the "Intelligent drone simulation" 1_total_sim author said he stopped for a while because he ran out of money. 
Drones were not a profession in the past, but a hobby.
i am starting to see why... 
it really difficult to produce anything unless you are deep into it, a real pro.
AI is much more complex, but the AI APIs are well done.
by contrast much of the drone tech is 
- open source
- Chinese components

activities past half year were Drone 80%, AI 20% focus

I am just like the bloggers, youtubers... I am doing this site for mys own profit. 
But not directly money, but personal accomplishment and a job.
but my hope i could still find a place in a compnay.
- maybe one way is to focus on the documentation (get a tech writer job)
- another to get prodcut manager/owner job (by showing what I have done with ziptieai)


<br> 


# Phases (3)

The ZiptieAI project (build/test, wiki, gdrive docs, and www sites) has 3 phases. I am near the end of phase 1 (24.0620).


#### Phase 1 basic build/fly/document for core platforms 2023.11-2024.06

but missing so many details to build the drones. The youtubes, websites looked great, until you actually tried to do something.

what was originally the first part of the wiki (what I worked on in late 2023) is now epic 3 content. I did this because I was led to believe this is how you should do things. Nothing farther from the truth.

The result: this wiki was a mess. has been WIP for half a year. I would find anything in the internet i could get to work, do it, document, and as i leraned more and more I understood the real concepts. and how to organize things. it was a long process (but the typical process for projects that do not have a good conceptual / documentation (realistic) already worked out).


#### Phase 2 clean up the docs (especially wiki/gdrive_docxs) 2023.06-2024.09

- update concepts (concepts can only be really finished only after you have the hands on experience)

- also clean up references (concepts, tech refs, etc.)


#### Phase 3 basic build/fly/document for core platforms (long term starting late 2024)

do missing parts.

- AP
- advanced (mission platforms, special projects)
- ROS
- focus on AI (learn AI algo's, video)
- FC APIs (mavlink, mavsdk, python, c, c++, etc)


<!--

## Wiki / docx (Gdrive) development phases

In late 2023 I started out with drones by doing the [Total simulation](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-1-Total-simulation) Youtube series tutorials, which I put at the start of this wiki. I thought after that I could just slap together some quadcopter that would carry my AI companion computer. I had no idea what I was getting into. 6 months later [Total simulation](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-1-Total-simulation) was near the end of this wiki.

During the past 6 months I have probably reorganized this wiki a dozen times as I better understand how things work. The last major reorg was on 24.0529 (maybe I got it right this time). **But I still have a lot of work to do**. I also have a lot of cleaning up to do with the docx files on the [Gdrive](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm). Its hard enough to document this stuff when you are an expert already, but I was also learning the basics. So the docx's are at times more like lab notes.

So its a long process to get things done.  





The current dev process ("dev" means your personal development) follows closely the wiki structure
- 1 Learn how to shop for components and tools.<br>
  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/368422b1-a674-4962-b540-db4627941a08)
- 1b During the build/fly process, refer to the [Reference](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-7-Reference) material ([Tech overviews](https://github.com/terrytaylorbonn/auxdrone/wiki/7a-Tech-notes) and [Config files].(https://github.com/terrytaylorbonn/auxdrone/wiki/Part-7-Config-files)). These (will) provide a lot of background info. Understand the inner workings of the main drone tech.<br>
  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/77921f94-c18b-458c-b715-73cc82938a92)



## Epic 1: Build/fly FPV drone

- 1c Learn how to fly quadcopter using [FPV simulators](https://github.com/terrytaylorbonn/auxdrone/wiki/FPV-simulators). Learning to fly a copter is nothing like a fixed wing, and learning to fly will be like learing to ride a bike or drive a car (it will take time).<br>
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/836a3eea-f795-439a-9310-abaebc1d98dd)
- 3 Build an FPV drone (INAV or BF).<br>
  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/c1aef1e6-506a-4244-94de-b31f1c65a90f)

## Epic 2: Build/fly Pixhawk drone with AI

- 4 Build a Pixhawk drone (PX4) with basic AI capability (maybe object dectection, recognition, tracking).<br>
  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/fa721c08-924c-408e-be61-45cdca2916df)

## Epic 3: Missions

After finishing the above, then comes the really the really interesting stuff:
- 5 Build mission platforms.<br>
  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f2d7b0ec-760b-4875-90a7-66fbcac29bd0)
- 6 Explore advanced topics.<br>
  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/3a0c6f47-c823-4525-84b8-3cf4cb41ea98)

-->

