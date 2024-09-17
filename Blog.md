24.0808, 0913

TODO: 
- 13.4-1_.docx @ end of S3E4 dusty: "@1700 this is tracking by detections. IN a real app, need temporal based kalman filtering on the results, so taht there is frame to frame tracking."
- update wiki overview
- [best sbc's](https://www.youtube.com/watch?v=Cbr28iZDPFA)
- (24.12) https://www.youtube.com/watch?v=yvufK0LV1w0    Object Tracking and Following with a Drone Using Pixhawk and ROS2 w/ XRCE-DDS - Farhang Naderi, URI  [PX4 Autopilot - Open Source Flig](https://www.youtube.com/@PX4Autopilot)

<br>

## CURRENT FOCUS IS ON APIs 24.0917

After getting back from Ukraine, my focus for now has shifted to APIs. See [Part 63 APIs](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-63-APIs).

<br>

## 24.0812 Studying Python

I've been studying (doing hands-on demos) various python (including AI) topics, and will continue for the next few weeks/months. Taking a course this fall at a local uni. Preparing.. need certifcation. I will post my own strategy to cover the topics of interest for an AI drone builder at some point in the future. Right now not posting my working docs because they have personal account notes, etc. Still in Kyiv for next month.

Also will try to figure out the basic of creating CC programs for drone autonomous target homing (part 13c [CC autonomy algorithms (Kalman track)](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-13c-CC-autonomy-algorithms)).

![image](https://github.com/user-attachments/assets/d02764c3-37c8-4b57-9ee1-bd80369eaecb)


<br>

## 24.0807 the ziptie'd ai drone race is on (ai autonomous attack drones)....

from Russia with love...

https://www.youtube.com/watch?v=CfUT2fJa6O4

![image](https://github.com/user-attachments/assets/008d3917-73a0-4c05-b95c-f8bd94ca9a68)


<br>

## 24.0807 aws computer vision demo

[Computer vision engineer](https://github.com/terrytaylorbonn/auxdrone/wiki/Computer-vision-engineer)

![image](https://github.com/user-attachments/assets/aaae8f18-f5ce-4323-8c03-f08d15f1c593)


<br>

## 24.0806 Great blog article.. talks about the future phase of the war. And using AI for long-term warfare.

![image](https://github.com/user-attachments/assets/ed3fd430-55db-45d2-8caa-27a312d227ec)

FPV-Дроны с Машинным Зрением: Будущее Обороны

https://www.youtube.com/watch?v=1KKlGFHGG0U

[Кофе с Любарским](https://www.youtube.com/@SLubarsky)

<br>


## 24.0806 Reorg epics 3-5

I really focus on the big picture (especially since I find the details challenging :) ), so constantly thinking how to better organize things. I think the following org makes more sense for epics 3-5: 

- EPIC 3 adding AI to Pix drone (force drone to do something really simple based on recognized external object)
  - (7) First get **AI running on CC** that uses camera output
  - (8) Use the AI to **control the copter** (very simple use of mavlink API, just land, etc)
  - (9a) Use SIH (SW in HW) to **simulate**. Basic sim (need this to do anything more advanced). 
- EPIC 4 Making the copter autonomous. There are basically 3 things needed for this:
  - (13) CC **AI algorithms** (using various AI api's.. *advanced versions of what did in (7)*)  
  - (11) Using the FC Mavlink "server" API by sending commands from the CC/GCS using the **client side Mavlink APIs**. This controls the copter. *Advanced version of what did in (8)*.
  - (13c) **NEW CC autonomy algorithms**. Like Kalman filter tracking (I know nothing about this stuff). How to fine-tune control the copter so that it smoothly performs the mission. **Got to thinking about this 24.0805 when I saw Russian-language blogger discuss. See [15.1 AI Kamikadze](https://github.com/terrytaylorbonn/auxdrone/wiki/15.1-AI-Kamikadze).**
- EPIC 5 Platforms. Focuses on creating mission ready platforms. 
  - (14) **Firmware dev**. Maybe need to modify the FW for certain missions (not sure about this).
  - (15) **Mission platforms**. This the real final goal. Right now what interests me the most is the autonomous kamikadze mission.
  - (16) **Special projects**. Such as stealth comms, etc.

![image](https://github.com/user-attachments/assets/a21667a7-a5b9-407d-ba3a-d82df3ab99f0)

<br>


## 24.0730-0803 Simplified version of Nvidia (Dusty) AI fundamentals course 

For details see **[Document 13.4-1 covers Nvidia tutorials (by Nvidia expert Dusty)](https://github.com/terrytaylorbonn/auxdrone/wiki/13.4-AI-CC-Jnano#document-134-1-covers-nvidia-tutorials-by-nvidia-expert-dusty)**.

   ![image](https://github.com/user-attachments/assets/06af61b6-c1c8-40bb-aa39-067e005df535)


This is a much easier to follow version of the git/youtube content from Nvidia 
- Shows reorganization of Nvidia content (took me well over a week of effort; I added numbered subchapter headings).
- Shows tests on my Nano (I verified all steps).

  ![image](https://github.com/user-attachments/assets/73615d10-75c5-4a63-8c0e-975da2f9f9da)



<br>


## 24.0730-0731 Dusty demos S3E2 – IMAGE CLASSIFICATION Inference works on Nano in Kyiv

**For details see [13.4-1_ai-nvidia_v17_24.0731.docx](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ) // search for "S3E2 (TERRY)"**

Amazing.. After 3 weeks of travel, bus/train rides, airbnbs, etc I finally fired up the Nano today and tried the [Dusty object inference demo](https://youtu.be/QatH8iF0Efk?t=402) and .. it worked :) I am not using the Docker, but rather a local build (that I built months ago; Docker was too slow). So now ready to continue with rest of Dusty demos. 

The slow (cable) internet, the small table, the mismatch in electrical plugs, *only 1 external monitor*, etc etc are making this less than pleasant... I miss my home workshop back in Indiana! Add to that what is probably a case of the latest strain of Covid (Mr. Fauci + Chicomm bioweapons labs, the gift that keeps giving). 

setup in my Kyiv Airbnb (I did not lose anything during the trip!)

![image](https://github.com/user-attachments/assets/5f92c236-474d-417d-bb05-8f27ebc25674)

Nano processing of images

![image](https://github.com/user-attachments/assets/fad5fcb8-dfe3-4f9e-ba7f-86df4a9c407c)

Nano processing of video.

![image](https://github.com/user-attachments/assets/6ca94296-cb5f-4e30-a375-1aedab25d007)


<!--
<br>

## 24.0724 Nano AI / Dusty demos

[Gdrive](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ)

![image](https://github.com/user-attachments/assets/09aec2b2-acd5-443e-a0e0-549891b28a3a)
-->



<!--
<br>


## 24.0722 Ukrainian drone developers will soon be making drones "with AI"

After 4 days of rolling blackouts in Lviv (I lost power unexpectedly while updating this page; the lost of power means loss of the internet connection, and because I am in Airbnb's I can't just hook up a UPS to the router; I have to power down my Pc because it doesn't last long on the battery), I finally setup my little home office (screenshot below). Not easy to focus on work in such conditions. Right now just reviewing, studying previous material I wrote (hope to get a good "long-term" setup in Kyiv soon). And reviewing quite a bit of the coverage by my favorite Ukrainian/Taiwanese bloggers about 
- the massive failures of the Secret Service to provide basic protection for the Republican POTUS candidate and 
- the incumbent Democratic party's chaotic attempts to determine who their POTUS candidate will be.  

Ukrainian military media has recently been talking about the upcoming Ukrainian drones that will have AI built-in to attack targets without human intervention. They talk having small force of drones hovering in a region, ready to attack (without human input) basically anything that moves. They would use the same level of tech that ZiptieAI has focused on (I am re-studying material I studied half a year ago so that I can start to implement upon my return to the USA). 

I had (somewhat unrealistic) hopes of somehow getting a job (actually more like an internship) building drones in Ukraine. But seems like that wont be happening. But I will continue to follow what they do, because their level of sophistication will be fairly low (these are mainly non-government groups building drones financed by donations; the official government is too busy managing the big-money military projects), about what my little one-man ZiptieAI show can accomplish. 

*My temp home office in the my lastest Airbnb (the 4th in 2 weeks; I like to move around)... the monitor is taped to the table... off to Kyiv in a few days*

![image](https://github.com/user-attachments/assets/30767ac5-3f59-4883-b2f8-4bd94b36c59d)


<br>


## 24.0718 Roaming power outages in Lviv (Ukraine)

Its 4am, and I am updating this blog. The longest time block with electric that my building block (in Lviv) has is 2-6 am. So having to adjust to when I have electric (no UPS).  And I was just starting to adjust to the time difference!! Air raid warnings in the evenings, record heat... but the people here in Lviv's tourist hotspot (central old town) are handling things well with humor and small power plants. 

No visible police presence all evening. Yet relaxed atmosphere. 

Nothing like getting a little bit close to where the action is to motivate working harder on the AI drone stuff once I am back in the USA.  Not sure that can work much here (a UPS that would cover up to a 5 hour period would help things here, but would be a bit heavy to lug around in the luggage).

The worst part: Lost my mouse. Working with touchpads on my PCs!!!

*Following shows the daily plan for rolling blackouts... the power companies here are doing a great job in managing a difficult situation*

![image](https://github.com/user-attachments/assets/711043be-ef26-42a4-b58d-e35e63077ca9)
-->


<br>


## 24.0705 Travel configuration works

Will start travelling tomorrow. Tested my travel setup, seems everything is working :)

Powered up, ran object recog test, and the copter (just the FC) went into land mode. :)
- Red: FC with ETH adapter (Nano commands to FC via ethernet)
- Blue: Nano with camera.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/65493a7f-5ad9-4987-885b-2ea0acb7e46c)

Started QGC (on Nano) to check status. Note "Land" in yellow box.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e9b94419-18c6-47d8-97cd-2176c26e7ada)

The stand for the monitor is too heavy, so use the travel fan. :)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/8881b765-673d-4f5a-ace3-803ff0970cf8)

Note enough USB ports on Nano, but the extension works. Might need to use USB sticks on travel.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/0b9dd07c-bba9-4790-92f6-4c3c64f0fc45)



<br>


## 24.0704 Yet another reorg :) 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/09a8e8d2-8002-4d20-a0ae-22d9f331ef0d)


I am really big on organization and concepts. I reorg'd the last epics 4/5 into epics 4-6 (see diagram below). Time to redo (yet again) the [Wiki organization (5 epics)](Wiki-organization) and the [Youtube playlist](https://www.youtube.com/playlist?list=PLmnFkPProsgNIudvrzATlQk4UHZL5kDlg). :)  

The change was motivated by a better understanding (I think its better) of what **HITL, SITL, Matlab, and ROS are (now epic 6)**. For ZiptieAI drone purposes, basically PITS "[Pie in the sky](https://www.britannica.com/dictionary/pie-in-the-sky)". PITS means
- Too complex. You require an entire dev team to integrate. Especially with the AI routines *(AI is a core focus of ZiptieAI)*. Since I am learning this stuff on my own, a big focus is avoid rabbit holes and PITS.
- Whats the point? Sure if you are building customized proprietary drones with a big dev team, then fine. But that's not the ZiptieAI focus *(ziptie'ing components is a core focus on ZiptieAI).* 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/1d368122-40eb-4771-8577-7bf33c2228ba)


<br>


## 24.0703 SIH + object detection + mission interrupt working !! (big milestone)


The doc [9.0_SIH_nano_px4_ETH_v07_](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t) shows how how I (somehow, magically) got SIH + object detection + mission interrupt working (simulation test)
- SIH (sw in hw)
- nano-px4 connection via ETH (ethernet on telem3)
- obj recognition interrupts mission and lands copter when nano sees human 

This is an important milestone *(just a few days before my trip to Lviv/Kyiv)*. HITL demanded too many resources, and I saw no value from using jmavsim. SIH seems to be a practical way to test the logic of python programs on the CC (Nano) that are to be used to make the copter do (potentially complex) maneuvers in response to the Nano AI detecting something. This logic needs to be simulation tested before trying in the field. 

Note: I have not seen any other demo like this one that includes the actual setup details. The details for this demo are still a little bit rough. I wanted to get this working (and posted on the wiki) before july 4th and before my impending summer (working) vacation in Lithuania/Ukraine that starts 6th july. Never thought I would actually get a demo of this all working before 6th july!

PS: New [wiki page: 9.0 SIH NANO/PX4](https://github.com/terrytaylorbonn/auxdrone/wiki/9.0-SIH-NANO-PX4). 

##### Demo summary 

Person recognized (my fingers) when i opened camera shutter (copter is already flying SIH mission)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/71055bc8-eb82-431e-bd2e-0b411425de43)

 
Nano switches (pymavlink) copter mission mode to land // copter lands.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/089e9d0f-29dd-4d89-8e80-8df6b9e25038)


 
test setup (everything running on pixhawk 6c and nano)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/fe54edb2-8892-4b96-8a15-1fb499c56e6d)




<br>


## 24.0701 HITL (partially worked) / SIH (promising) tests


[9.0_HITL_SIH_px4_nano_ETH_v04_24.0701.docx](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t)
is very sparse text with many pics description of tests with HITL/SIH. 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/d181563d-1f40-458c-a9ed-38b22d754525)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b7f1de6d-a314-43f6-87b9-ddfcf803d6a5)



![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e182fb98-28fb-4317-8750-0a95e0aea9fe)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/efc8cfcb-304c-4947-87a5-bd01b7958934)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f3bef6d8-3028-4bee-890f-ec73bc9cfbec)


<br>


## 24.0701 successful test of telem3/ETH connection nano<>6c (kitchen test of "land" command to fc)

Need this so that can run HITL (I need to use the USB for HITL, so run NANO<>6c via telem2 or telem3/eth).

See [8a.1 Connect/code](https://github.com/terrytaylorbonn/auxdrone/wiki/8a.1-Nano%E2%80%90PX4-connect-code)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/0b975159-90f5-437b-a151-1460e97c97bd) ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7a541420-d777-46ab-b89d-169243509893)

<br>


## 24.0630 reorg'd EPIC 3 "add AI to pixhawk drone" docs

I think the org below makes sense:
- part 7: setup the cc (nano or pi5/4), cam. also: qgc/startup scripts
- part 8: setup connect/code, then kitchen/field test. for one of 4 combinations
  - NANO <> PX4
  - NANO <> AP
  - PI <> PX4
  - PI <> AP

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/29c05486-5349-4261-a375-e47e9e80388e)

<!-- 
- I rearranged the 7.2.2 docs, moved around content.
- These docs are about the Pixhawk 6c <> Nano/PI5 connection variations. This is a major hassle with the 6c. 
- Now focusing on doc 7.2.2b_px4_nano_TELEM3-ETH_, getting eth connection between 6c PX4 <> Jnano.
Nano
- [7.1b_nano_px4_connect_.docx](https://drive.google.com/drive/folders/1eVXk6uqvKbY8qdOTGVSPfAdQDtaJMwVY)
- [7b.1b_nano_ap_connect_.docx](https://drive.google.com/drive/folders/1eVXk6uqvKbY8qdOTGVSPfAdQDtaJMwVY)
PI
- [8.1b_pi_px4_connect_.docx (todo)](https://drive.google.com/drive/folders/1LyXbEugF1KwE3rFLVQY5uZ9PHoQO-il3)
- [8b.1b_pi_ap_connect_.docx (todo)](https://drive.google.com/drive/folders/1LyXbEugF1KwE3rFLVQY5uZ9PHoQO-il3)
-->

<br>




## 24.0629 xponential 24 holybro pixhawk with jetson **ORIN** nano baseboard ($400)

They packaged together the jetson **ORIN** nano ($500) .. thats wwhat I am trying to do manually with the jetson nano ($150) :).

https://youtu.be/BLXh2JWJ3kc?t=251

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/d8d33a72-2954-4e42-a914-93f063dfeab9) ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7b644956-9c2e-4bef-a156-0a3229fe7114)

$1500 with Orin all preconfigured.. nice, if it works, if the quality is there. **If good reviews, i might get one, stop working on the low level grunt stuff, and just focus on the AI :)**.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/435438e8-da0f-4bde-8e3f-e26e4600e4b6)

PS: The following video is about the Ukrainian "Lucky strike" drone. Looks quite similiar to the X-650 (from Holybro, discussed earlier in the video above). Lucky Strike uses Ardupilot! 

https://youtu.be/nQBN8oW8so0?t=74

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b990b1db-5fbc-43bc-b69b-48d40b88a81f)



<br>

## 24.0626 Created a [Youtube playlist for ZiptieAI](https://www.youtube.com/playlist?list=PLmnFkPProsgNIudvrzATlQk4UHZL5kDlg)

This is the first time I have created Youtube videos, so still learning the basics. 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/2ab45c5f-27b4-4876-8d3a-0e63bb783628)

<br>

## 24.0623-26 cleaning up wiki pages, gdrive folder names, file names, etc

Updated [shopping list](Shopping-list) added.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/68320da7-4573-4070-95a4-1298e4f34213)


<!--
Needed to do this for a long time... WIP

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b11ca923-37bf-4cd3-acbd-f2d6ca3e6ee0)
-->

<br>

## 24.0619 evening !!! first successful AI object recognition (person) / CC forces land / OUTDOOR test !!!

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a7b99ded-85f6-46a9-a306-13c13c97ce1c)

[7.2.2 Flight build test in outdoors](https://github.com/terrytaylorbonn/auxdrone/wiki/7.2.2-Pix6c-PX4-AI-JNano-flight-build-test-in-outdoors)

In this [video](https://drive.google.com/file/d/1-6VjV4IWqmLufwK3L3T3u-JGvlRBZUGo/view?usp=drive_link) (note the load motor noise from the struggle to keep all that extra weight in the air) I put the copter into loiter (hold) mode and then walked around in front of the camera... the nano AI recognized me as human, and put the copter into land mode (it overrode the loiter mode). Just a 10 second video, but a big deal for me. :)

My first test flight AI object recog with this Pixhawk PX4 copter, and it worked. I am having great luck with this copter. 

Note: I did not use a laptop. I just brought the copter to the field, powered on and tested. This was the process:
1. Stand behind the camera.
1. Open camera lid. 
1. Turn on TX-12 RC.
1. COnnect Pixhawk 6c FC to 4s battery.
1. Connect Nano to its phone charger battery. 
1. Use RC to take off in stabilize.
1. Flick switch to go into loiter mode.
1. (where video starts) Walk in front of camera (which was pointing down slightly).
1. (THe Nano sends command to copter to go into land mode). 

Next test will be with mission flight. But tonight I preferred to fly the copter in a slightly different location, so flying the saved in eeprom mission was not possible (dont need a mission to verify the functinality anyway).

Note: I put the Nano+battery at the bottom because I was afraid that the copter leg design was not strong enough to hold the weight on land. The problem is its not easy to fly with the weight at the bottom. But it worked good enough.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b47871e5-da5f-443e-90fd-3176aa1f09cf)


<br>

## 24.0619 !!! first successful AI object recognition (person) / CC forces land / kitchen test !!!

[Video](https://drive.google.com/file/d/1zaa8GGAGs7Igj6Eood6cUzoleBEdxOTT).

For details
- [7.2 JNano](https://github.com/terrytaylorbonn/auxdrone/wiki/2c.1b-Add-JNano-and-camera) 24.0612
  - [7.2.1 Kitchen build test](https://github.com/terrytaylorbonn/auxdrone/wiki/7.2.1-Pix6c-PX4-AI-JNano-kitchen-build-test)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/0edd9d5a-2a1a-401d-95a2-64fc2d47644b)


<br>
