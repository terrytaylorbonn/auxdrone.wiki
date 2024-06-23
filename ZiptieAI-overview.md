24.0623

ZiptieAI overview
- Sites (this wiki, Gdrive, websites)
- Motivation (for creating ZiptieAI)
- Phases (the 5 phases of my work on ZiptieAI)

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

### 1 New career focus on AI

I lost a dream job a few years ago because of the DoD "vaccination" mandate. I then worked on 2 6-month contracts (both extended to a year) for 2 different companies. The last job ended when the startup project failed. I wanted to take a break and study some things on my own. I started focusing on AI in October 2023. I was impressed with API's that made it possible to "easily" use some very complex algorithms (that worked amazingly well). 

### 2 The AI drone "distraction" (AI on a ziptie'd quadcopter)

I was in Ukraine in late 2023 and was impressed by Ukrainian drone development. I started exploring drone simulation while in Ukraine. I assumed that building an actual drone (back in the USA) would be the easy part (wrong). I came up with the following concept for my drone studies:

  - **Ziptie drones**: Front-line Ukrainian soldiers often use zip ties to configure a drone package. My focus is on learning the components (HW and SW) that can quickly be  "ziptied" together for any mission. *Below: A zip tie drone on the cover of [The Economist](https://www.economist.com/leaders/2024/02/08/killer-drones-pioneered-in-ukraine-are-the-weapons-of-the-future)*.<br><br>
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/cc9e76ef-51dc-4329-9b4a-17bc3940b1b3) <br><br>
  - **AI**: Lost connection to the drone pilot? Carry on without him. Want to swarm the target? No problem, send an intelligent group of drones to do the job. You implement the AI routines on a companion computer (a PI4/5 or Nvidia Jetson mounted on the drone that sends flight commands to the drone flight controller). *Below: AI object recognition running in a simulator (part (10) [SITL (total sim) (1)](Part-10-SITL) shows how to this step-by-step).*<br><br>
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/88673061-7217-4c55-8f94-13de23110606)



### 3 Not so fast....

But building/flying the drones has taken much longer than expected. Its really difficult to get things working unless you are really deep into the tech. AI is much more complex, but the AI APIs are well done. By contrast much of the drone tech is 
- Open source with
- Chinese components

My activities for the first half of 2024 were were 80% drone and 20% AI.

### 4 Turning this into a job

I started working on ZiptieAI in December 2023. Great experience. But my hope has been to create something that will help me land a good job. That might be a challenge. 

The author of the excellent "Intelligent drone simulation" video series (part (10) [SITL (total sim) (1)](Part-10-SITL)) said (5 years ago) that he stopped for working with drones for a while because he ran out of money. Apparently there was not a lot of money to be made in open-source drones (drones were not a profession, just a hobby). 

The reason for that is probably because most professional applications of drones require a lot of re-development of many of the open source components. There was a period during the early stages of Ukraine war where there was a big market for "ziptied" drones, but that period will soon be over. The Ukrainians have formed private companies that are doing what western companies did ~5 years ago, namely switching to more customized development. 

Which leaves me where? Its my hope that (with ZiptieAI as a personal project that demonstrates my qualifications) I could land a job (preferably working with drones) as a 
- Product manager/owner
- Tech writer


<br> 


# Phases (5)

*Just a rough plan; the future phases will undoubtedly differ from this plan.*

I have reorganized the wiki probably once a month for the first half of 2024. I would find something in the internet I could get to work, document my steps, and as a result I understood one more piece of the puzzle that was the big picture concepts. And how to organize this wiki. It was a long process.

But as of June 2024, the wiki reorg was more or less complete. It was then I started to focus on phases. I came up with 3 main phases for the ZiptieAI project. Phase 1 is nearing completion right now (24.0621).

#### Phase 1 (epics 1-3): Basic build/fly/document at least 1 platform variant for epics 1-3 (2024.01-06)

Phase 1 is to get the content for the [Getting into the air ASAP](Getting-into-the-air-ASAP) in good shape. 

Note: What was originally the first part (phase 1) of this wiki (what I worked on in late 2023) is shown below in grey boxes (most of it is now epic 4 content). This happened because 
- I could not get my original plan target systems to work (parts (3) and (6) in diagram below).
- I understood better what a newcomer needs to focus on (FPV simulators and actually flying FPV drone, NOT total simulation (SITL, Gazebo and ROS)).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7c88d02b-8b0d-49a6-84b3-980b792142b8)

#### Phase 2: Clean up the docs (2024.06-2024.09)

- Clean up the step-by-step directions in the Gdrive docx's (take what are sometimes basically messy lab notes and distill into clean docx's)
- Update concepts (you have to have hands-on experience to write the concepts)
- Clean up references (concepts, tech refs, etc)

#### Phase 3 (epics 1-3): Ardupilot (and Betaflight again) (other firmware?)

Get the content in good shape (or create missing content) for doing what was done in [Getting into the air ASAP](Getting-into-the-air-ASAP) on other platforms (BF, AP). 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/68624cdc-6109-4cff-8aef-4b84d7afd2a2)

#### Phase 4 (epic 4): AI advanced (the big focus)

Advanced AI requires simulation (HITL, SITL), usage of various FC-resident API's (MavSDK, etc), ROS messaging, and AI algorithms. In phase 4 update/create the required content. I hope this will become my major focus before the end of 2024.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/16610db4-85c5-493b-98b6-5a33ae4a8fe6)
  

#### Phase 5 (epic 5): Advanced platforms

Not sure I would ever get into advanced platforms. For a one-man show like ZiptieAI that might be a bit too much. But I might try, and in any case I'd like to collect study material and ideas.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/397977ef-00fb-4107-aad8-249b2942b404)










<!-- ================================================================================

#### Phase 5 (epic 3): Firmware / (Pixhawk) APIs

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e54f1d49-3b32-456f-a8e1-d51300f679ca)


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

