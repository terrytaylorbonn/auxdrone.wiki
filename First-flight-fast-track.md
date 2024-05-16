If you are new to the drone world, looking at the right column of this wiki is a bit intimidating (click "*A short history of ZiptieAI*" at the bottom of this page for an explanation of why I did things this way). As a newcomer to the field, you need to get hands-on experience, to get your own drone in the air. ASAP. So I came up with the idea of a "first flight fast track" (FFFT) that shows how to build and fly a drone ASAP.
 
To get a copter in the air within 1-3 weeks all you need to do is
- **1 Order components** as recommended in [Shopping list](https://github.com/terrytaylorbonn/auxdrone/wiki/Shopping-list).  
- **2 Build and fly** your copter as described in [4a Basic platform build / SBee F405](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-4-Basic-platform-build).

In the wiki pages mentioned above you will see **"FFFT" (WIP)** directions for a quick drone build that are 
- Step-by-step, with very few options
- For a very specific build (SpeedyBee v405 flight controller, TX-12, RP1 receiver, etc)

You will not find a better intro to the drone world than the FFFT. I know that because I myself never found such a demo (I learned the hard way). 





<details>
  <summary><i>A short history of ZiptieAI (WIP)<i/></summary>
<br>

This section describes why I built ZiptieAI (and later added FFFT). 
Its basically a short history of my start (late 2023 to the present) with AI + drones.

### 1 How and why I got into the chaotic quadcopter world

I was working on contracts that got extended. 
But the jobs kept ending because 
- Product failed (startups)
- Personnel changes (good tech colleagues replaced with not-so-good colleagues)
- I had a dream job with AI company, but was fired because of the DoD experimental mRNA injection mandate (5 weeks before Biden had his SOU in congress with no social distancing and no masks). I had natural "immunity" and was working 100% remote. 

I needed a change. A restart.
A career in some stable field. 
I wandered around a few months doing various tech demos and finally decided on AI. Spent a few months studying (my notes are at [2.5 AI study](https://github.com/terrytaylorbonn/auxdrone/wiki/2.5-AI-study)).
Then somehow made my way to drones. More specifically drones and AI. 
These seemed like an ideal way to brush up on 
- C, C++, python, linux and 
- Documentation tools

And (most importantly) start my own long term project (career change).
I expected drones to be easy. Simple. After all the experts all made it sound that way. 
And it was OPEN SOURCE! :)


### 1a focus on AI... need a carrier

i thought
- simulate. focused on simualte becuase ONLY complete demo-big-picture. Iquads. was 5 years old. major effort to get running. NONE of the commentors actually did the demos.
- get AI working
- then buy a donre kit, plop the ai on.

### 1a1 but first HITL. sim sim sim, i was told.

problem: these sim tools were too complex. but good for verifying CC sending flight commands to FC.
but enough of this nonsesne... need to get something flying. 

### 1b finally drone. why kit?
- need more control.
- understand construction.
- led to believe would be easy. 
- part4b. i went with ardu on x500. x500 woudl only take 15 mins to assemble. minimal instructions. chinese. i gave up afte days ...

### 1c i build the first parts ziptieai around this 
while doing the ai. 

### 1d. i was misled. or better said "conned"
- ardu is utter chaos.
x500 after week
  - motors not turn.
  - same on f405 
  - experts? help? its open source!
    - nowhere detailed accurate complete info (like for intelligent quads simulation)
    - telling me to read docs... what docs? 
    - crap tools like the ridiculous mission planner.
- trij "they had a terrible" time. thats when i realized i had been scammed.
- then bardwell video x500 .. "i am out of my comfort zone!" and in the end he skipped all kinds of stuff, pawned it off as a complete tutorial.

### 3 crap hw
chinese components. 
- adding chaos. how to pay?
- no docs.
- poor quality.

### 4 switching gears

discovered slowly (found a youtube video) about other optoinos.

#### 4a NGO got me on BF
- wow... professional quality tools and docs. not this disgusting ardupilot junk.
- got FPV in the air quakly, but not have what i wanted (the functionality of ardu).

#### 4a1 tried ardu on FPV ... installed, but the same motor problem
- the ardu experts tell me to read some ridiculosu garbage docs.
- no param file anywhere.

#### 4b switched to PX4... and the x500 works!
- this is what i should have done from the start.
- open source, but industry supported. why it split off from ardu.
- ardu wanted no industry ownership. so no owners, no one maintains usabiliyt, and ardu gods think that makes accessible.
- but still the chatoic pixhawk world.

#### 4c INAV. 
- kind of like BF, but with some things that px4 (ardu) have.

#### ...was slowly putting all of the pieces together

### Part 5 then discovered stm32 quality. (part 5.. lots of other tools)
- renewed my faith in this hobby/business.
- its all stm32 based, but with chinese cheap manufacturing wrapped around it.

### Part 6 mission platofroms

### what i woudl hhave done then if i knew what i know now


The quadcopter world is chaotic. Building your first quad with no assistance is not fun. The big picture docs are very few (that's one reason why I created ZiptieAI). You think you finally found a great step-by-step tutorial that leaves you lost half-way through. The Youtubers make videos that avoid difficult subjects. No numbered steps (and every step matters). And rabbit hole directions, like "oh yes, you can also do this.. for other options see the link... only do this if you want to ...". 

- would have followed the FFFT path.
- dont want to reorg my site.. i still eventually wanted to focus on AI (and sim).
- so created FFFT path.
enjoy (hope someone actually uses it, reads it )

NOTE: FFFT is a WIP, started on 24.0515; it might take me a month or 2 before I get around to it; if you actually read this far, then send me an email at [ziptieai@gmail.com](mailto:ziptieai@gmail.com) if you'd really like to see the FFFT directions sooner.

add part 8 "project challenges"



















<!--
########################################################################
########################################################################



from learn.microsoft.com/en-us/azure/devops/project/wiki/markdown-guidance?view=azure-devops#add-a-collapsible-section

  ## Heading
  1. A numbered
  2. list
     * With some
     * Sub bullets




</details>



  - [4a.1 Batteries](https://github.com/terrytaylorbonn/auxdrone/wiki/4.1-Batteries)
  - [4a.2 Test rig](https://github.com/terrytaylorbonn/auxdrone/wiki/4.2-Test-rig)
  - [4a.3 RC config (Tx<>Rx)](https://github.com/terrytaylorbonn/auxdrone/wiki/4.3-Peripherals-config). Getting the RC (the device with the 2 sticks and all the switches) config right is a big effort.
  - [4a.4 Firmware build](https://github.com/terrytaylorbonn/auxdrone/wiki/4.4-Firmware-build)
. For FFFT, just downloaded the latest.
  - [4a.5 SpeedyBee F405v3 config](https://github.com/terrytaylorbonn/auxdrone/wiki/4.5a-SpeedyBee-F405v3-config). This also includes first "kitchen table" flight test.
  - [4a.6 Video/GPS config](https://github.com/terrytaylorbonn/auxdrone/wiki/4.7-Video-GPS-config)
  - [4a.7 Carbon fiber frame](https://github.com/terrytaylorbonn/auxdrone/wiki/4.6-Flight-rig). Move the components from the test rig to the carbon fiber frame (I did not do this; I prefer to stick with the test rig; I am mainly interested in testing configs, not flying).
-->