This wiki page is longer than most, but I highly recommend that any "lone wolf" (working by yourself) "newbie" (newcomers to the drone hobby/profession) read this to understand what you are getting into before investing your time. Contents:

- 1 The unexpected challenges
- 2 A recent example (24.0324)
- 3 Switch to proprietary systems?
- 4 The Elon Musk school of drone dev 



#### 1 The unexpected challenges

There have been some unexpected, rather challenging aspects of this project:

- **Few examples with (complete) details**. This is THE big challenge. Usually you can figure out what to do for your particular configuration if you have just one well documented step-by-step example. For example, the **[Intelligent Quads Youtube series (AP1-5)](Part-1-Total-simulation)** gave me my start with drones. The series is almost 5 years old and outdated, but it has step-by-step instructions (which would have been much much easier to use if it was (1) updated constantly and (2) steps were numbered, as is the norm for ZiptieAI). 
- **No organized conceptual overview**. The Quads example was one of the *very few* examples that really focused on the conceptual overview (also a norm for ZiptieAI). 

The reason for this is quite simple: The key hobbyist drone software is **open source**. 

- A few (really great) **developers do the core work for free**. But they have limited motivation to make it easier for newbies to get involved (after all, they spent a great deal of time hacking their way into the business). The result is a lot of things are missing or outdated. 
- Drone expert hobbyists (often Youtube bloggers) create **documentation (docs, Youtube, demos, etc) for their fellow hobbyist-experts** (not newbies). They may claim its for the newbies, but they leave out key details or gloss over problems (you don't notice the missing core info until you try to do something). They are also **very concerned about maintaining good relationships with manufacturers** that send them free stuff to praise on their blogs.

#### 2 A recent example (24.0324)

I recently for the first time connected (wirelessly) an RC (*below left*, what you hold in your hands while manually flying a drone, often called a "transmitter", "TX") to the "receiver" (*below right in the red square*, the small device on the drone, sometimes referred to as "RX"). Note that both devices transmit and receive :) (something never explained). 
 
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/22e78e75-c6c6-40b8-beaa-9b432ffc29d3)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/9e11ff36-9143-441e-9694-33cd3a7b21ee)

The configuration for this was insanely complicated (many steps), chaotic (errors), and confusing (terminology, no docs) (the dreaded 3 C's). For details on how I accomplished it for my setup (2 days of effort) see **chapter "RC<>RP1 setup" in [3.1-4_hitl1_px4_final_testing_.docx](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t)** (*yea, yea, I realize the text is rough, spelling, punctuation, grammar errors, but the critical info has all been accurately recorded*). The best source of info was from the wild, straight-talking, irreverant "drain man" Youtuber (link in the doc). 

I spent 2+ days on this. I had to downgrade (to 3.11) Python on my PC. I had to first install an old version on the RX before installing the latest version. **Nowhere did I find a basic simple explanation of (1) what we were trying to do and (2) the steps to do it** (for just one example configuration; my docx is a WIP that will explain this). I really appreciated the responses I got to my posted question in a forum, but nothing helped ("everything you need to know is in the docs", no, the details are NOT there). 

#### 3 Switch to proprietary systems?

An option would be to switch to DJI or other proprietary systems. But then you really are just a consumer, and have very limited options to learn the inner core of how things work (a possibility with open source). ZiptieAI is about learning the ropes, self-education, so that you can ziptie together great custom solutions to specific requirmements ASAP (not just know how to operate the latest toys). And this kind of knowledge just might be your ticket to a new drone dev job.

Note that affordable proprietary solutions are all **from mainland China**, which causes concerns about 

- **Payment methods** (sharing your credit card info).
- **Quality issues (returns), documentation, etc.**
- **Delivery**.
- **Installation of drivers and software from China** *(I will address these issues in the future)*. 

#### 4 The Elon Musk school of drone dev 





