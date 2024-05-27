<!--

get stuff from OPenTX Uni *************************************


1 youtube videos never include the RC<>RX.
  they just say "i cover that in another video"
  they then use some old receiver that works with their old rc tx.
  because they dont want to bother trying to do edgetx.
2 in that "other video" they dont show the step by step for a single tx/rx.
  they might show a bunch of rx's, and say "choose whatever you want".
  this makes you select an rx easliy that does not work..
  and then you end up buying another and anotehr until you get something working.
  (and thats good for their sponsors that give them free stuff).

The videos can not be maintained.
My wiki + gdrive docx's can be.
I can go thru my docx's 6 months from now, 
they are step by step, 
so i can easily replicate, find problems, update.
you cant do that with youtube vidoes (or fancy websites)



ExpressLRS definitive getting started guide
Joshua Bardwell
https://www.youtube.com/watch?v=J3Hg2f7RL1A&t=0s
this expert is pure gold. 
he really helped me get an idea of what needs to be done.
but often (usually) his videos did not provide complete info i needed to get going.
I would have bought whatever he did a video on...
but he never talks about a single very detailed example.
and so i was lost.

@200 open source.. thats what makes it appealing.
the developer put all this work into the proejct.. becuase 
they just want to.. i dont know! 
whats wrong with them? i dont know.. but they created it.

@615 
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/0bc5f65f-eb0e-4f3c-9405-cc6652e1f118)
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








what did i do?
Main steps
- had to figure out what Tx/RX to buy. NOT EASY.
1. Configure the RP1 (version 2.5.2; see below)
2. Configure the RC (version 2.5.2; I just wanted to see if it works; it did not) 
3. Upgrade both to 3.3.2 (works)
Python downgrade!
I had to downgrade to 3.11. see section 1.3.

-->

In May 2024, I watched what was for me a very inspiring drone video: [Understanding OpenTX - What helped me the most](https://www.youtube.com/watch?v=w33syhcWsHM). During the first 3 minutes the author gives an honest summary of his (initially) very negative experience trying to configure OpenTX (the OS for the RC stick controller you use to control a drone). He talks about how he almost gave up on OpenTX. I was so happy to hear an honest assessment of OpenTX (EdgeTX) that I bought him a $5 coffee. "Honest"? Spend enough time watching Youtube videos from drone experts who get the latest gadgets from the drone manufacturers for free, and you'll start to understand what I mean. 

I myself started with EdgeTX, a follow-on to OpenTX. It took me 2 full days of frustation before I got my setup to magically work. For the details of what I did, open [4.3-1_TxRx_(SBEE)_tx12-rp1_v22_24.0401.docx](https://drive.google.com/drive/folders/1WlY6zvOpCwWWgh_mhLvZRCXwSPR9WZ7B), and start reading at "0a Overview" until "RP1 went solid green" (disclaimer: this was my first time configuring an RC, so my process was rather chaotic). There is also a [wiki page](https://github.com/terrytaylorbonn/auxdrone/wiki/4.3-Peripherals-config) that summarizes the docs on the Gdrive (this is a great example of how this wiki makes it easy to find tech docs). 

I initially tried to find answers in a [discussion group thread](https://discuss.ardupilot.org/t/am-i-correct-in-how-to-connect-elrs-receiver-to-the-pixhawk-6c/100577/16). Note the desperation of some of the participants and my comment at the end. Its hard to have anything but praise for the experts in the discussion group, because they are helping for free (the wonderful business model that is open source). I just wish they would stop telling me its easy and that I need to read some confusing and poorly maintained documentation.   

2 months after I got the RC working, I had finally spent enough time hacking around that I finally understood how it all worked. I summarized my understanding in [7a_tech_overview_#5_RC-RX-FC_v04_24.0525.docx](https://drive.google.com/drive/folders/1R1ARg4jw0iTMR_6UeNNsEmrSWqSzS_05) and on the [wiki page](https://github.com/terrytaylorbonn/auxdrone/wiki/7a-Tech-notes) (disclaimer: I am not 100% sure that all the details in my (rough draft) doc are correct).  

This is an example of why I created ZiptieAI (a work-in-progress). The goal is to help myself (and others) avoid the rabbit holes and spend more time creating great AI drone platforms.
