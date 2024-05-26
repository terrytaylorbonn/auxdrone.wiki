This is the ZiptieAI wiki. For a quick intro read: 

- [The ZiptieAI project](The-ZiptieAI-project)
- [Project sites](Project-sites)
- [Wiki organization](Wiki-organization)

#### Why ZiptieAI?

In May 2024, I watched what was for me a very inspiring drone video: [Understanding OpenTX - What helped me the most](https://www.youtube.com/watch?v=w33syhcWsHM). During the first 3 minutes the author gives an honest summary of his (initially) very negative experience trying to configure OpenTX (the OS for the RC stick controller you use to control a drone). He talks about how he almost gave up on OpenTX. I was so happy to hear an honest assessment of OpenTX (EdgeTX) that I bought him a $5 coffee. "Honest"? Spend enough time watching Youtube videos from drone experts who get the latest gadgets from the drone manufacturers for free, and you'll start to understand what I mean. 

I myself started with EdgeTX, a follow-on to OpenTX. It took me 2 full days of frustation before I got my setup to magically work. For the details of what I did, open [4.3-1_TxRx_(SBEE)_tx12-rp1_v22_24.0401.docx](https://drive.google.com/drive/folders/1WlY6zvOpCwWWgh_mhLvZRCXwSPR9WZ7B), and start reading at "0a Overview" until "RP1 went solid green" (disclaimer: this was my first time configuring an RC, so my process was rather chaotic). There is also a [wiki page](https://github.com/terrytaylorbonn/auxdrone/wiki/4.3-Peripherals-config) that summarizes the docs on the Gdrive (this is a great example of how this wiki makes it easy to find tech docs). 

I initially tried to find answers in a [discussion group thread](https://discuss.ardupilot.org/t/am-i-correct-in-how-to-connect-elrs-receiver-to-the-pixhawk-6c/100577/16). Note the desperation of some of the participants and my comment at the end. Its hard to have anything but praise for the experts in the discussion group, because they are helping for free (the wonderful business model that is open source). I just wish they would stop telling me its easy and that I need to read some confusing and poorly maintained documentation.   

2 months after I got the RC working, I had finally spent enough time hacking around that I finally understood how it all worked. I summarized my understanding in [7a_tech_overview_#5_RC-RX-FC_v04_24.0525.docx](https://drive.google.com/drive/folders/1R1ARg4jw0iTMR_6UeNNsEmrSWqSzS_05) and on the [wiki page](https://github.com/terrytaylorbonn/auxdrone/wiki/7a-Tech-notes) (disclaimer: I am not 100% sure that all the details in my (rough draft) doc are correct).  

This is an example of why I created ZiptieAI (a work-in-progress). The goal is to help myself (and others) avoid the rabbit holes and spend more time creating great AI drone platforms.


<!-- 
<br><br>
=======================================

<br><br>
-->

#### Latest progress

*Note: Git wiki is a great tool. Its "simple" and fast. But its not easy to change page names (such as "Home" for this page). So you may notice a page name in the right TOC that does not match the actual page name. Fixing such little mistakes takes a non-trivial amount of effort in Git wiki. I will fix such problems eventually (after things stabilize).*

24.0525 Moved to a [carbon fiber frame](https://github.com/terrytaylorbonn/auxdrone/wiki/4.6-Flight-rig) (and fixed the damage from the crash into the tree). Lets see if that helps for [flight 2 (outside)](https://github.com/terrytaylorbonn/auxdrone/wiki/4a.8-Flight-2).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/95915c2e-b943-4cbe-8c21-a9e258ee932c)


24.0524 First fairly useful version of the [shopping list](https://github.com/terrytaylorbonn/auxdrone/wiki/Shopping-list) posted.

24.0523 Copter modifications for flight 3. See if this makes things more stable. 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/50442570-4e7e-4ac6-9109-a5733fd676b1)


24.0523 Reorg'd the Wiki structure yet again. See right pane.

24.0521 Added my first tech overview (*[7a Tech overviews](https://github.com/terrytaylorbonn/auxdrone/wiki/7a-Tech-notes)*). These tech overviews will explain tech concepts behind major copter subsystems that the experts never explain (or problems/issues they conveniently ignore when telling you how easy things are).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b54aec24-4921-4b40-bad8-5a67ea101687)



24.0520 SBee/INAV first (outdoor, untethered) flight is a success! See [4a.5 Flight 1 (outside)](https://github.com/terrytaylorbonn/auxdrone/wiki/4a.5-Flight-1).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7ac5360f-5de3-401d-8801-923d66735d40)   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ee90344f-b6bf-4f55-9fdc-da8352043af2)
 

24.0515 Created page [Part 7 Config files](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-7-Config-files). Describes types of config files that will be stored on the [gdrive](https://drive.google.com/drive/folders/1R1ARg4jw0iTMR_6UeNNsEmrSWqSzS_05). These files are the critical result of configurations, but for some reason the experts rarely talk about them. File types include .hex, .bin, .yml, .etx, .txt.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7442baf9-9b35-4523-8999-0c9f1ba05cd9)



24.0514 Updated [The AI part](https://github.com/terrytaylorbonn/auxdrone/wiki/The-AI-part) with a unique definition of AI for the the ZiptieAI project.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f598ae27-feb7-4402-b15e-c8223ab903b0)


24.05 Started to build/modify/understand the messaging chain for PX4 drone (goal is, among other things, "stealth" drone (all comms over wire, no wireless xmissions... see [5.6 Stealth (wired comms)](https://github.com/terrytaylorbonn/auxdrone/wiki/5.6-Stealth))):
- *24.0511 Built edgtx (rc firmware). Goal is to understand how RC comms with FC (via Rx). See [5.5 PA5 RxTx dev](https://github.com/terrytaylorbonn/auxdrone/wiki/5.5-TxRx-dev)*.
- *24.0505 Ran my first px4 mod. Tested on Pixhawk 6c. See [5.2 FC FW dev](https://github.com/terrytaylorbonn/auxdrone/wiki/5.2-FC-firmware-dev).*
- *24.05 Built PX4 (firmware). Tested on Pixhawk 6c. See [4b.4 PB4 Firmware build](https://github.com/terrytaylorbonn/auxdrone/wiki/4b.4-Firmware-build-6c)*.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5b9e4f1b-162b-420c-9389-2e73ede69d62)


24.04-05 Built and kitchen flight tested my 2 test platforms:
- *24.0507 Installed INAV on SpeedyBee F405 and completed "kitchen table flight test". See [4a.5 SpeedyBee F405v3 config](https://github.com/terrytaylorbonn/auxdrone/wiki/4.5a-SpeedyBee-F405v3-config).*

- *24.0415 Installed Betaflight (BF) on SpeedyBee F405 and completed "kitchen table flight test" (my very first build). See [4a.5 SpeedyBee F405v3 config](https://github.com/terrytaylorbonn/auxdrone/wiki/4.5a-SpeedyBee-F405v3-config).*



![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/c9cd3113-1937-4e86-96af-f959df6ae49e)

- *24.0422 Installed PX4 on Pixhawk 6c and completed "kitchen table flight test". See [4b.5 Pixhawk 6c config](https://github.com/terrytaylorbonn/auxdrone/wiki/4b.5-Pixhawk-6c-config).*

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5edb83ca-52c7-4f23-99f4-18741ee2286c)







