(24.0603,0620 WIP)

*"The key thing about open source, the developers are volunteers, so treat them with kid gloves".*

This is a long Wiki page, but worth the read if you are a newcomer to the drone world (as I was 6 months ago).
- The goal (AI on a ziptie'd quadcopter)
- [Why its so difficult to get started in the quadcopter world](Why-ZiptieAI#why-its-so-difficult-to-get-started-in-the-quadcopter-world)
- [The arduous process I went through to setup an RC/receiver](Why-ZiptieAI#the-arduous-process-i-went-through-to-setup-an-rcreceiver)
- [Example: An expert's oversimplified "definitive guide" for RC/receiver config](Why-ZiptieAI#example-an-experts-oversimplified-definitive-guide-for-rcreceiver-config)
- [Mainland Chinese components](Why-ZiptieAI#Mainland-Chinese-components)
- [Summary](Why-ZiptieAI#summary)


## The goal (AI on a ziptie'd quadcopter)

  - **Zip tie**: Front-line Ukrainian soldiers often use zip ties to configure a drone package. My focus is on learning the components (HW and SW) that can quickly be  "ziptied" together for any mission. <br><br> *A zip tie drone on the cover of [The Economist](https://www.economist.com/leaders/2024/02/08/killer-drones-pioneered-in-ukraine-are-the-weapons-of-the-future)*.<br><br>
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/cc9e76ef-51dc-4329-9b4a-17bc3940b1b3) <br><br>
  - **AI**: Lost connection to the drone pilot? Carry on without him. Want to swarm the target? No problem, send an intelligent group of drones to do the job. You implement the AI routines on a companion computer (a PI4/5 or Nvidia Jetson mounted on the drone that sends flight commands to the drone flight controller). <br><br>*Below: AI object recognition running in a simulator (part [1 Total simulation](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-1-Total-simulation) shows how to this step-by-step).*<br><br>
   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/88673061-7217-4c55-8f94-13de23110606)




## Why its so difficult to get started in the quadcopter world

- The combination of open-source no-ownership software (*"developers are volunteers" who hate writing documentation for "newbies"*)and mainland Chinese manufacturers results in a very complex environment for new users. 
- The professional Youtube video bloggers are a great help, but they are primarily focused on keeping happy those manufacturers who send them free stuff and give them free expert advice. When you try to replicate what they did in a video, you discover that a lot of important details are missing (but they did get you to buy their sponsors drone stuff). They never never provide parameter files or a complete description of their final setup. 
- The expert programmers who work on open source projects are great people who work for free. But they have limited interest in explaining to "newbies" how to use their product.
- Expert drone builders/fliers are not interested in the really time-consuming task of creating videos that really show you all the (very important) details you need to get started.


#### *Example: A "getting started" with drones video (with no details)*

The video [Watch these 56 minutes if you want to start flying FPV drones](https://www.youtube.com/watch?v=YFUZN3QIwJ0) is from one of my favorite bloggers/pilots. He has created some really great videos. But I spent an hour watching this video, and got little from it. Its fun to watch, and provides a lot of great general advice. But it provides no detailed documentation, no specific path to take (typical of youtube videos), and the last 2/3 is about racing. When you really start to build/fly, you don't need entertaining videos (especially about racing), but rather dry straight-to-the-point step-by-step guidance that enables you to get into the air ASAP. That is truly exciting. That is ZiptieAI (WIP).* 

<!--
## The Youtube blogger business model is to sell stuff
These youtube vidoes always seem to 
- Bypass the RC<>RX setup.  They just say "I cover that in another video". Then they use some old receiver that works with their old RC. Its because they dont want to bother trying to go through TX/RX config again.
- Not show the step by step for a single TX/RC.  They might show a bunch of RX's, and say "choose whatever you want". 

The ensuing confusion is good for sales: You end up buying RX's until you get something that works (and thats good for their sponsors that give them free stuff).
-->



## The arduous process I went through to setup an RC/receiver

A great example of what I mean is my experience setting up an RC/receiver. The following summarizes:



- *[0 The task](Why-ZiptieAI#0-the-task)*
- *[1 The rocket science required to setup radio controllers: What did I have to do?](Why-ZiptieAI#1-the-rocket-science-required-to-setup-radio-controllers-what-did-i-have-to-do)*
- *[2 My best guess: An EdgeTX/ELRS functional overview](Why-ZiptieAI#2-my-best-guess-an-edgetxelrs-functional-overview)*
- *[3 What exactly is EdgeTX and ELRS? (I am still not sure) (I am still not sure)](Why-ZiptieAI#3-what-exactly-is-edgetx-and-elrs-i-am-still-not-sure)*
- *[4 Finally: One honest expert that admits he almost gave up on OpenTX](Why-ZiptieAI#4-finally-one-honest-expert-that-admits-he-almost-gave-up-on-opentx)*
<!--
- [4 The Youtube blogger business model is to sell stuff](Why-ZiptieAI#4-the-youtube-blogger-business-model-is-to-sell-stuff) 
- [5 An example from one of my favorite expert bloggers](Why-ZiptieAI#5-an-example-from-one-of-my-favorite-expert-bloggers) -->

### *0 The task* 

It took me 2 full days to setup an RC/RX. Nowhere have i seen overview diagram of the RC/TX components and the config process. I get the impression that the Youtube experts dont know. Below is my best guess.
- (1) TX (aka transmitter, RC, radio, radio controller) that, in response to the movements of its sticks/switches, sends wireless radio signals to the 
- (2) RX (aka receiver), which basically translates the radio signals into flight commands that are sent to the 
- (3) Flight controller (FC) that then modifies the rotor motor speed to implement the flight movements / modes the pilot requested (by moving the sticks / switches on the RC). 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/56a48369-d5a8-4538-a1a9-2fa18a5d7466)


### *1 The rocket science required to setup radio controllers: What did I have to do?*

I documented my steps in [Gdrive](https://drive.google.com/drive/folders/1WlY6zvOpCwWWgh_mhLvZRCXwSPR9WZ7B) doc 4.3-1_TxRx_(SBEE)_tx12-rp1_v22_24.0401. Search for "Main steps".

Summary (this required 2 full days)
- Had to figure out what Tx/RX to buy. NOT EASY.
- Docs for the RX was a laughable little note. Basically nothing.
- Setting up ELRS
    1. Python downgrade! I had to downgrade to 3.11. See section 1.3.
    2. Configure the RP1 (version 2.5.2).
    3. Configure the RC (version 2.5.2; I just wanted to see if it works; it did not) 
    4. Upgrade both to 3.3.2 (works).



### *2 My best guess: An EdgeTX/ELRS functional overview*

The following is my best guess at how all the components work together *(you probably dont want to read through this, but it shows how complex the inner workings are, and anyone planning to do the configuration needs to understand this))*.

#### (1) RC/TX components

A very rough first draft. 

- EdgeTX (TX/RX firmware, basically like OS)
  - (O1) PC makes connection to TX via wifi and Edgetx (edgetx implements wifi on tx).
  - (O2) Click SYS button on TX to access edgetx settings (?).
  - (O3) Edgetx has access to ELRS (??)
  - (O4,O5) same on receiver. 
    
    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/60e42cc2-e7b5-4486-a12c-985aae50a2ca)


- ELRS (radio tranmission flow, basically like low-level OS network drivers)
  - Sticks and buttons (T1) on the RC are inputs to model.
  - model outputs (T2) go to (T3) ELRS firmware which sends out via radio HW to the RX via (T4) ELRS radio protocol.
  - (T5) RX Hw receives and ELRS FW extracts commands.
  - (T6) RX outputs via CRSF or SBUS protocol the FC (T7).

    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f9adfb39-00ca-4372-9717-e6f76496f782)

- LUA scripts (kind of like Contro Panel in Windows (??))
  - (L1) download ELRS scripts to PC, then from PC to TX (L2). 
  - the edgetx OS can run the compiled lua scripts, giving access to internal functionality.
  - (L3) this allows to use lua provided options on screen to modify (L3) ELRS radio settings, such as "limit max power".

    ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/546d971c-f145-4924-b816-2348b0d99bf0)

#### (2) Configuration process

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5fd3c552-4650-40ff-8f18-6a6378484e86)



### *3 What exactly is EdgeTX and ELRS? (I am still not sure)*

Here are a few explanations that will confuse you even more (the AI explanations are the best, but they only rehash what they find elsewhere).

#### A good Youtube video [Intro to Express LRS • For ELRS Novices](https://www.youtube.com/watch?v=AdgBoYJNI0M) 

@4:00 "I want to show you what Express LRS is all about. It about radio tech, its Lora, spread spectrum, its just a different way to modulate rf frequencies... @4:55 They package modulation capability into SW/FW that you can use in modules on your radio. ELRS is responsible for doing this."  

The above text gave me a vague idea at best. This video is one of the best, but it has
- No functional diagrams.
- No overview, no content structure (and it 65 mins long)
- No concepts section

Note: The most important part of the video is @5:35, where he explains the open source business model: **"The key thing about open source, the developers are volunteers, so treat them with kid gloves"**. 

#### The Google "What is express elrs" AI generated overview

The best explanation I have found: "ExpressLRS (ELRS) is a radio frequency (RF) communication technology that allows for remote control of ground vehicles and aircraft. It's an open-source radio control link that aims to provide a high refresh rate, low latency, and maximum range. ELRS is capable of high packet rates (up to 1000 Hz) and extreme sensitivity, with some ranges exceeding 100 km using 2.4 GHz hardware. Because it's open-source, ELRS is also less expensive than other systems."

#### The Google "What is EdgeTX" AI generated overview

Again, the best explanation I have found: "EdgeTX is open-source firmware for remote control (RC) transmitters used in hobbyist activities like flying. It's a customizable platform that supports many RC protocols and is compatible with a variety of transmitters from different manufacturers."

From Edgetx.org: "EdgeTX is an open-source firmware for remote control transmitters used in hobbyist RC (radio-controlled) flying and other activities. It is highly customizable, allowing users to configure their transmitters and adjust settings to suit their individual preferences and specific needs."




### *4 Finally: One honest expert that admits he almost gave up on OpenTX*

In May 2024, I watched what was for me a very inspiring drone video: [Understanding OpenTX - What helped me the most](https://www.youtube.com/watch?v=w33syhcWsHM). During the first 3 minutes the author gives an honest summary of his (initially) very negative experience trying to configure OpenTX (the OS for the RC stick controller you use to control a drone). **He talks about how he almost gave up on tryhing to configure OpenTX.** I was so happy to hear an honest assessment of OpenTX (EdgeTX) that I bought him a $5 coffee. "Honest"? Spend enough time watching Youtube videos from drone experts who get the latest gadgets from the drone manufacturers for free, and you'll start to understand what I mean. 

I myself started with EdgeTX, a follow-on to OpenTX. It took me 2 full days of frustation before I got my setup to magically work. For the details of what I did, open [4.3-1_TxRx_(SBEE)_tx12-rp1_v22_24.0401.docx](https://drive.google.com/drive/folders/1WlY6zvOpCwWWgh_mhLvZRCXwSPR9WZ7B), and start reading at "0a Overview" until "RP1 went solid green" (disclaimer: this was my first time configuring an RC, so my process was rather chaotic). There is also a [wiki page](https://github.com/terrytaylorbonn/auxdrone/wiki/4.3-Peripherals-config) that summarizes the docs on the Gdrive (this is a great example of how this wiki makes it easy to find tech docs). 

I initially tried to find answers in a [discussion group thread](https://discuss.ardupilot.org/t/am-i-correct-in-how-to-connect-elrs-receiver-to-the-pixhawk-6c/100577/16). Note the desperation of some of the participants and my comment at the end. Its hard to have anything but praise for the experts in the discussion group, because they are helping for free (the wonderful business model that is open source). I just wish they would stop telling me its easy and that I need to read some confusing and poorly maintained documentation.   

2 months after I got the RC working, I had finally spent enough time hacking around that I finally understood how it all worked. I summarized my understanding in [7a_tech_overview_#5_RC-RX-FC_v04_24.0525.docx](https://drive.google.com/drive/folders/1R1ARg4jw0iTMR_6UeNNsEmrSWqSzS_05) and on the [wiki page](https://github.com/terrytaylorbonn/auxdrone/wiki/7a-Tech-notes) (disclaimer: I am not 100% sure that all the details in my (rough draft) doc are correct).  

This is an example of why I created ZiptieAI (a work-in-progress). The goal is to help myself (and others) avoid the rabbit holes and spend more time creating great AI drone platforms.








## Example: An expert's oversimplified "definitive guide" for RC/receiver config

[ExpressLRS definitive getting started guide](https://www.youtube.com/watch?v=J3Hg2f7RL1A&t=0s).
This expert is pure gold. He really helped me get an idea of what needs to be done. But his videos rarely provide the complete info I need to get thigns running. The following is a summary of his "definitive" "getting started" guide to setting up the RC/TX (the quotes are not exact). Note that
- Steps are not numbered.
- No overview of what we need to do.
- No system diagrams.


@2:00 "Open source is what makes ELRS appealing. The developers put all their work into the project for free! I don't know what's wrong with them!". He really summed it well. :)

@6:15 He shows all the radio modules he has. Later in the video (@15:10) he says "I have all these modules. The privelege of being a Youtuber I guess." He has that privelege as long as he keep the manufacturers happy by pushing their wares, not for getting you started easily. They also help him with any tech problems. This is how the business works.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b2aebd1a-c62f-4e86-9901-33d9c955330c)

@6:30 He starts showing the steps. No overview, no specific HW. He explains nothing about TX, RX. I have at this point no idea what RX to buy (I luckily chose the right one, but it took a long time to decide).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b2eb09f7-10e1-44fe-8ccc-5ec1e80b1af7)

@8:40 "A Lua script runs on a radio and helps to config the system." What does that mean? 

@11:20 We finally get started. @12:00 "Get FC up and working and connect your RX." One sentence. Thats all. Then back to configuring the Tx. 

@17:30 "There are 3 ways to flash. I will show you all 3." No please show me the simplest way! The passthru method is too complicated for even him to understand. Method 2 requires the installation of drivers on your PC.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/2c5b87dd-d801-4a74-9830-653596eb33de)

@21:00 He shows method #3, the one beginners all want. The easiest way. But he shows both sub-methods. Confused yet? I have been working on this stuff on and off now for 2 months, yet I still struggle to follow this video.

@24:30 TX module firmware update for some crap module. An error that is not an error. 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/58dca701-0a4e-4e78-852d-45226b260432)

@25:30 He finally talks about the home Wiki network which is the easiest way. @26 and @37 he finally shows this for TX/RX.

@28:40 2 ways to flash receivers (WHAT DOES FLASH DO??). Is this what ELRS is, the FW to connect to the wifi?
- Via wifi (recommended).
- Betaflight passthrough. A complicated method.

@30:50 He describes the insanely complex method of passthrough on RX's. Solder then remove some bridge. "OMG Why would you ever do this?". @32:00 Flashing via FTDI. "Obscure method, use only if you brick your module."  Why are you talking about this?

@32:30 "Before doing that, look at Lua scripts (packet rate options (WHY TALK ABOUT THIS!), telem ratio, switch mode hybrid > wide, aux1 must be high  armed or you will have probelems, max power, dynamic power). I am totally confused. 

@36:50 "And that is everything you could possibly want to know". It was more than I wanted to know, and not nearly enough to get started.

He has another video [Easiest Way To Flash and Bind ExpressLRS!](https://www.youtube.com/watch?v=MFFUsN9ZHSU&t=89s). He says he made this shorter video because viewers were complaining about the previous 40 min video. They just wanted something that showed how to do the basics (those lazy viewers just want to see how to get things working). He then talks about all the basics he wont cover in this video. :)









## Mainland Chinese components

Another aspect of the "Ziptie" philosophy is how to deal with the quality problems of mainland Chinese brand components in hobbyist drones. 



### 1 For a newbie, a bad component can easily mean a week of effort

You have no idea where the problem could be.

### 2 Bad components that you hear nothing bad about

SpeedyBee products are all the rage lately. Good advertising, cheap prices. Their F405 FC/ESC combination is kind of a standard. But I had some real problems with the SBee components:
- F405 FC connectors were crap. I had to cut up the plastic on one to get the connection to work. 1+ days of effort. I wasted another day before I could even find the source of the problem. I almost bought a different FC.
- F405 ESC pad for a wire to a motor came loose from the substrate. Its just hanging there.. still works, not sure how long.
- T-800 VTX was junk. I swapped in a cheap Zeus, and it worked (and verified that I was not doing anything wrong with the T-800).  



### 3 The problem with mainland Chinese brands

I worked at Huawei in China. It was an eye-opener. I worked in China for years, speak and read the language. Once a Chinese manager told me about the attempt to develop products in China. It didn't work. They shifted design and development back to California. Companies like Huawei (and DJI) make some quality stuff because these are not really China-based companies. 

But most of the components you will buy for drones are from truly China-based companies (quality standards and control are defined in China). This cause the following problems:
- Quality (nothing is thrown away at the factory)
- Complicated and insecure payment and delivery (and returns)
- Documentation and website issues


### 5 A big help: Amazon.com reviews and return notices

Amazon warned me about the Speedybee FC (see [Shopping list](https://github.com/terrytaylorbonn/auxdrone/wiki/Shopping-list)). I bought it anyway because its kind of the defacto standard. But in general you want to read product reviews on Amazon.

*Note: When I mentioned the SBee quality problems in some forum (Ardupilot I think), the "experts" mocked me for saying the the SBee FC was low quality. Until I posted the Amazon warning. They probably knew about the problems already, but did not want to admit it.*


### 6 Summary

Have the **Ziptie mentality. If something doesnt work, then ziptie in something that does. Try to always have a backup.** 












## Summary

If you read this far, then I hope I impressed upon you the challenge in getting started with drones (by yourself):
- There is nobody running the shop. Its a lot of Chinese components and open-source software with little real documentation (especially for beginners). 
- The Youtubers are probably your best source of info. But their presentations are often out of date, unorganized, and incomplete.


### *A wiki + docx's is the best doc format*

A drone is a very complex flying machine. All config details matter. Wiki + docx's can
- Provide an global, organized big-picture view of the drone world. The blogger videos by comparison are at most organized into a bunch of playlists. There is no structured organization of their content.
- Guide you step-by-step through complex startups.
- Be maintained and updated easily (not possible with Youtube videos).

The ZiptieAI EdgeTX/ELRS docx is not pretty, not easy to read, but the next time I have to go through the rabbithole of setting up EdgeTX (the process might change significantly), I can easily update the content to the newest standard. You can't do that with a youtube video (or fancy websites). Videos can not be maintained.

### *If you want to succeed in drones, I highly recommend the following:*
- Look for specific instructions for specific harware. **Buy hardware to fit the instructions**. ZiptieAI will provide such info (WIP).
- Document if you do anything special. You will need to know the details when something goes wrong or when you have to repeat something a few months later.
- Expect to spend a lot more time than you expected. Learn how to use forums and web search sites. Become a patreon subscriber of a few experts (that will help to get some answers). Never give up. 
- Join a local drone club, remotely if physically is not possible.
- Have the **Ziptie mentality. If something doesnt work, then ziptie in something that does.** I spent several weeks trying to get Ardupilot running on both the FPV (small) and Pixhawk (large) drones (I got everything installed, but could not get the motors to turn). Everywhere I read that AP was better for beginners. I switched to PX4 (instead of AP) and things just worked. 



<!--
After working with Chinese drone parts and open source SW for months, when I first started working with European STM32 products (some test boards and SW tools) a few months ago, I was (quite pleasantly) shocked by the quality of the HW, SW, and docs. 


*but their general attitude toward newcomers is sometimes almost hostile (recently I read a complaint from an expert about how he tires of telling newcomers the same things all the time; he did not appreciate my comment that they might consider documenting key required steps when configuring a drone)*. It reminds me of my former Russian colleagues in a Western software company I worked at in the mid 1990's in Russia. My colleagues (who were desperate to work under Western management for Western currency), in response to my typically Western claim that you have to make a product easier to user for the customer if you want it to be successful, matter-of-factly responded with the traditional (Soviet) thinking that customers who wanted to use our software had to be willing to spend the time to figure out how to use it.  -->




