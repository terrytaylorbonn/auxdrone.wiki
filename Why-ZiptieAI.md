(24.0527 under construction  .... *get stuff from OPenTX Uni*)


This is a long Wiki page, but worth the read if you are a newcomer to the drone world (as I was 6 months ago).

The hobbyist drone world is surprisingly not only *not user friendly*, but I would dare to say maybe even a bit *hostile to newcomers*. 
- The combination of open-source no-ownership software and mainland Chinese manufacturers results in a very complex environment for new users (after working with Chinese drone parts and open source SW for months, when I first started working with STM32 products (a test board), I was shocked by the quality of the HW, SW, and docs). 
- The experienced drone builders/fliers are truly a blessing. But they sometimes (seems to me) don't really understand the underlying principals and engineering of much of what they are using. They just know what to do from experience. Its really difficult to follow their instructions.
- The professional Youtube video bloggers are also a great help, but I get the impression that they are primarily focused on keeping happy those manufacturers who send them free stuff and give them free expert advice. Their videos look impressive at first, but when you try to replicate what they did, you discover that they kind of failed to mention quite a lot of rather important details (but they did get you to buy their sponsors drone stuff). 
- The expert programmers who work on open source projects are great people who give free advice (or sometimes ask you to "but a coffee" first), but their general attitude toward newcomers reminds me of my former Russian colleagues in a Western software company I worked at in the mid 1990's in Russia. Those colleagues (who were desperate to work under Western management for Western currency), in response to my typically Western claim that you have to make a product easier to user for the customer if you want it to be successful, matter-of-factly responded with the traditional (Soviet) thinking that customers who wanted to use our software had to be willing to spend the time to figure out how to use it. 

### An example of what I wrote above

The following summarization of my experiences setting up a RC/receiver* (see diagram below) will give you an idea of what you must be ready for if you want to get started in the drone world.   
- 1 The needle in the haystack ("honesty, is such a lonely word...") 
- 2 What exactly is EdgeTX, ELRS ?? (i am still not sure)
- 2b My best guess at the (1) RC/TX components and (2) config process
- 3 The rocket science reuqired to setup radio controllers ... what did i have to do?
- 4 youtube videos cant guide you through such complex setups
- 5 the youtube blogger business model... sell stuff 
- 6 An example from one of my favorite exepert bloggers
- 7 summary

*The following shows the 
- (1) TX (aka transmitter, RC, radio, radio controller) that, in response to the movements of its sticks/switches, sends wireless radio signals to the 
- (2) RX (aka receiver), which basically translates the radio signals into flight commands that are sent to the 
- (3) flight controller (FC) that then modifies the rotor motor speed to implement the flight movements / modes the pilot requested (by moving the sticks / switches on the RC). 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/56a48369-d5a8-4538-a1a9-2fa18a5d7466)


### 1 The needle in the haystack ("honesty, is such a lonely word...") 

In May 2024, I watched what was for me a very inspiring drone video: [Understanding OpenTX - What helped me the most](https://www.youtube.com/watch?v=w33syhcWsHM). During the first 3 minutes the author gives an honest summary of his (initially) very negative experience trying to configure OpenTX (the OS for the RC stick controller you use to control a drone). He talks about how he almost gave up on OpenTX. I was so happy to hear an honest assessment of OpenTX (EdgeTX) that I bought him a $5 coffee. "Honest"? Spend enough time watching Youtube videos from drone experts who get the latest gadgets from the drone manufacturers for free, and you'll start to understand what I mean. 

I myself started with EdgeTX, a follow-on to OpenTX. It took me 2 full days of frustation before I got my setup to magically work. For the details of what I did, open [4.3-1_TxRx_(SBEE)_tx12-rp1_v22_24.0401.docx](https://drive.google.com/drive/folders/1WlY6zvOpCwWWgh_mhLvZRCXwSPR9WZ7B), and start reading at "0a Overview" until "RP1 went solid green" (disclaimer: this was my first time configuring an RC, so my process was rather chaotic). There is also a [wiki page](https://github.com/terrytaylorbonn/auxdrone/wiki/4.3-Peripherals-config) that summarizes the docs on the Gdrive (this is a great example of how this wiki makes it easy to find tech docs). 

I initially tried to find answers in a [discussion group thread](https://discuss.ardupilot.org/t/am-i-correct-in-how-to-connect-elrs-receiver-to-the-pixhawk-6c/100577/16). Note the desperation of some of the participants and my comment at the end. Its hard to have anything but praise for the experts in the discussion group, because they are helping for free (the wonderful business model that is open source). I just wish they would stop telling me its easy and that I need to read some confusing and poorly maintained documentation.   

2 months after I got the RC working, I had finally spent enough time hacking around that I finally understood how it all worked. I summarized my understanding in [7a_tech_overview_#5_RC-RX-FC_v04_24.0525.docx](https://drive.google.com/drive/folders/1R1ARg4jw0iTMR_6UeNNsEmrSWqSzS_05) and on the [wiki page](https://github.com/terrytaylorbonn/auxdrone/wiki/7a-Tech-notes) (disclaimer: I am not 100% sure that all the details in my (rough draft) doc are correct).  

This is an example of why I created ZiptieAI (a work-in-progress). The goal is to help myself (and others) avoid the rabbit holes and spend more time creating great AI drone platforms.

### 2 What exactly is EdgeTX, ELRS ?? (i am still not sure)

#### 2.1a google "what is express elrs" AI Overiew

ExpressLRS (ELRS) is a radio frequency (RF) communication technology that allows for remote control of ground vehicles and aircraft. It's an open-source radio control link that aims to provide a high refresh rate, low latency, and maximum range. ELRS is capable of high packet rates (up to 1000 Hz) and extreme sensitivity, with some ranges exceeding 100 km using 2.4 GHz hardware. Because it's open-source, ELRS is also less expensive than other systems. 


#### 2.1b [Intro to Express LRS • For ELRS Novices](https://www.youtube.com/watch?v=AdgBoYJNI0M) @400

"i want to show you what express lrs is all about... its radio tech... its lora, spread spectrum, its just a different way to modulate rf frequencies"
what??? WE DONT NEED TO Know this TO USE IT!!!
a modulation technique? this is what 

**@455 what express does: they package modulation capability into sw/fw that you can use in modules on your radio** express lrs is open source responsible for doing this

**@535 key thing about open source.. these are volunteers, so treat tehm with kid gloves**. he sums it up perfectly.



#### 2.2 google "what is edgetx" AI Overiew

EdgeTX is open-source firmware for remote control (RC) transmitters used in hobbyist activities like flying. It's a customizable platform that supports many RC protocols and is compatible with a variety of transmitters from different manufacturers. 

from edgetx.org: "EdgeTX is an open-source firmware for remote control transmitters used in hobbyist RC (radio-controlled) flying and other activities. It is highly customizable, allowing users to configure their transmitters and adjust settings to suit their individual preferences and specific needs."

### 2b My best guess at the (1) RC/TX components and (2) config process

Nowhere have i seen overview diagram of the RC/TX components and the config process. I get the impression that the Youtube experts dont know. Below is my best guess.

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

#### (2) config process

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5fd3c552-4650-40ff-8f18-6a6378484e86)


### 3 The rocket science required to setup radio controllers ... what did i have to do?

[gdrive](https://drive.google.com/drive/folders/1WlY6zvOpCwWWgh_mhLvZRCXwSPR9WZ7B)
doc 4.3-1_TxRx_(SBEE)_tx12-rp1_v22_24.0401 (1)
search for "Main steps"

Main steps
- had to figure out what Tx/RX to buy. NOT EASY.
- the documentation for the RX was a laughable little note. basically nothing.
- setting up ELRS
    0. Python downgrade! I had to downgrade to 3.11. see section 1.3.
    1. Configure the RP1 (version 2.5.2; see below)
    2. Configure the RC (version 2.5.2; I just wanted to see if it works; it did not) 
    3. Upgrade both to 3.3.2 (works)



### 4 youtube videos cant guide you throught such complex setups

wiki+docx's (what i do) is much better.
- the first docx version is a lab notebook, trying to jot down any detail that might later be needed.
- gradually take that lab notebook and rework into a user guide.

the edgetx/elrs doc does look pretty, and its not easy to read.
but the next time i have to go thru the torture of setting up edgetx, 
i will find the details i need, and i can easily update it.

you cant do that with a youtube video (or fancy websites).
The videos can not be maintained.

### 5 the youtube blogger business model... sell stuff 

but maintaining really useful info is not the point of the pro blogger youtubes. its about their profession: getting clicks and selling stuff from manufacturers.

- 1 youtube videos seem to always bypass the RC<>RX setup.   they just say "i cover that in another video". then they then use some old receiver that works with their old rc tx. Its because they dont want to bother trying to do edgetx.
- 2 in that "other video" they dont show the step by step for a single tx/rx.  they might show a bunch of rx's, and say "choose whatever you want". this makes you select an rx easliy that does not work.. and then you end up buying another and anotehr until you get something working. (and thats good for their sponsors that give them free stuff).


### 6 An example from one of my favorite exepert bloggers

[ExpressLRS definitive getting started guide / Joshua Bardwell](https://www.youtube.com/watch?v=J3Hg2f7RL1A&t=0s).
this expert is pure gold. 
he really helped me get an idea of what needs to be done.

but often (usually) his videos did not provide complete info i needed to get going.
I would have bought whatever he did a video on...
but he never talks about a single very detailed example.
and so i was always lost.

The following is a summary of his "definitive" "getting started" guide to setting up the RC/TX.

@200 open source.. thats what makes it appealing.
the developer put all this work into the proejct.. becuase 
they just want to.. i dont know! 
whats wrong with them? i dont know.. but they created it.

@615 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b2aebd1a-c62f-4e86-9901-33d9c955330c)

@630 he starts showing steps, no step overviews, no specific hw.

@710 does not explain about tx, rx

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b2eb09f7-10e1-44fe-8ccc-5ec1e80b1af7)

i have at this point no idea what rx to buy.

@840 "lua script runs on radio and helps to config the system" ???
@1120 finally start to do soemthing.
@1200 get FC up and working and connect your RX. one sentence. 
   thats all.
then back to config Tx.
@1420 BINDING
binding 
@1510 "i have all these modules... the privelege of being a youtuber i guess"...
    these companies send him stuff for pushing their wares, not getting you started easily.
 they also help him with any tech problems.
  this is how the business works. 

NOTe
- steps not numbered.
- no overview of what we need to do.
- no sys diagram.

@1730 "3 ways to flahs firmware... i will show you all.. "
no please show me the simplest way !!
passthru... too compolicated to udnerstand
@1920 method 2: you need drivers.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/2c5b87dd-d801-4a74-9830-653596eb33de)

@2100 the way #3 we want, show this last. the easiest way (show this last)
but there are 2 sub-methods... both he will show
(confused yet? you never get a simple step by step for the simplest main way).

i have been working on this stuff for 2 months,
but at this piont just watching again i struggle to follow.

@2430  TX module firmware update ... some crap module

an error that is not an erro.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/58dca701-0a4e-4e78-852d-45226b260432)

@2515 he turns internal rf off// external on WHY DO THIS!!!!!!

@2530 talks about home wifi network... this is easiest way.
   now (at @26 of @37 he finally shows this)
   making a separate network if you dont trust.

@2730 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/10c9955a-b973-4c11-b838-96a96f3a4fba)

@28 flash by selecting wifi.
WHAT DOES FLASH DO??

@2840 2 ways to flash receivers 

1 via wifi (recommened)

2 bf passthru
- 1 appears in wifi.
- 2 build
- 3 copy firmeware. rx.
- 4 update <br>
  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/6c35e88c-5c84-48fd-98d5-f1788b213861)
- 5 finally connect to home network.

IS THIS WHAT ELRS IS.. THE FW to conect to wifi?

@3050 PASSTHRU ... COMPLCATED
solder then remove some bridge.
@3130 "OMG .. why would you ever do this?"

@3200 FLASHING VIA FTDI "obscure... for if you brick your module"

@3230  before doing that look at lua scripts
1 packet rate  options (WHY TALK ABOUT THIS!!!!!!)
2 telem ratio
3 switch mode    hybrid > wide
4 aux1 must be high armed ... or have probelems
5 max power
6 dynamic power

@3650 "and that is everythign you could possibly want to know" 
a good joke :).

i hope this enough to get started... NO IT WASNT.
that is obvious.

### 7 summary

So if you want to succeed, i recommend highly
- look for specific instructions for specific harware. **buy hardware to fit the instructions**
- build hands on. slowly, repeating steps.
- document if you do anything special.
- patience.
- **ziptie mentality. if something doesnt work, then ziptie in something that does.** I spent weeks (month?) trying to get Arudpilot running on both the FPV (small) and Pixhawk (large) drones. Everywhere I read that AP was better for beginners. I switched to PX4 (instead of AP) and things just worked. 






