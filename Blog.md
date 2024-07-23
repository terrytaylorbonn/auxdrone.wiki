


<br>


## 24.0723 Nano AI / Dusty demos

[Gdrive](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ)


![image](https://github.com/user-attachments/assets/8f0ebbc2-84e1-465a-aa33-e2028001b28c)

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

## 24.0617-0618 endless problems getting py script to recognize port AND get heartbeat (finally got a hack to work)

https://discuss.px4.io/t/pymavlink-script-not-getting-heartbeat-from-pixhawk-6c-sometimes/39261

<br>

## 24.0616 16:30  Will this brick fly? :)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/25aa7b33-c0b7-4334-b9a3-c41fb4a37c15)


<br>

## 24.0616 09:00 Look for solution in Matlab??

[Custom MavLink Packets with Simulink + Connect Multiple instances of Drones to QGroundControl](https://www.youtube.com/watch?v=rtTuKkhyDWM&t=27s)

what i really need is to know what qgc is doing to always get heartbeat. this video shows how to create a simulated drone and setup the heartbeat. 

@13:30 He sets up heartbeat emission

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/cbba71f4-67a6-4856-bdb9-9d9820bb6dbd)

@17:30 he is running the sim against qgc. i think the heartbeat part is in the red box.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/0e0b4d5d-e374-4c17-a5bc-3f0a6b5cd0b0)

what i want is to open his example code, and see what matlab generates for the heartbeat. but need to beg for a trial license extension for matlab (again). :)  this is why i added months ago section [3.3 HITL Matlab](https://github.com/terrytaylorbonn/auxdrone/wiki/3.3-HITL-Matlab).. i think much of the code for this stuff in px4 was generated in matlab (seems like much of the px4 software was generated.. it has that "generated" look and feel). need to study this in more detail eventually... this is the key (i think) to creating customized FC firmware (bloggers like to boast about creating their custom firmware, but never get into the details).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/17cade00-61fa-49dd-bb3e-f10dbcc0df02)



<br>

## 24.0615 progress on heartbeat problem

Seems like getting a heartbeat error. I posted in [px4 forum about this](https://discuss.px4.io/t/pymavlink-script-not-getting-heartbeat-from-pixhawk-6c-sometimes/39261).

figured out how to "coax" this to work after a lot of testing on this. Word file for details (with screenshots; see the two chapters “0615 …” for details of pixhawk 6c <> jnano object recognition tests)
E3-7.2.1b_jnano_pix6c_pymavlink_tests_v04_24.0609_0615
@ [E3-7 AI basic examples (2c) - Google Drive](https://drive.google.com/drive/folders/1eVXk6uqvKbY8qdOTGVSPfAdQDtaJMwVY)

setup

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b45898f0-98da-4556-a0a3-b206c7b444e6)



#### ethernet adapter / telem3

i ordered this ... thought about connecting via ethernet.. maybe try later.. been wanting to set this up and try.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/3c51fb63-6ad2-4733-a7e1-d52f1f5640e1)

If this does not work, them maybe try to start from 0... reinstall PX4. clean.

<br>


## 24.0614 evening QGC running on Jnano, receiving (not sending) mavlink


QGC can receive via holybro telem radio link from jnano.
Have not figured out how to send (is it possible) using py script via qgc?
That functionality once existed i think, but now gone.

See [flatpak_install_v02_24.0615](flatpak_install_v02_24.0615)



![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/deda7733-713e-44b7-bbea-d4a42ff78ce6)


<br>

## 24.0613,0614 morning Rabbit holes, rabbit holes....

Just when i thought i had it all completed... PX4 throws me a curve ball.

The link between JNano and 6c were working fine on 24.0609 (see [jnano_pix6c_pymavlink_tests_v03_24.0609.docx](https://drive.google.com/drive/folders/1eVXk6uqvKbY8qdOTGVSPfAdQDtaJMwVY)), 


![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/885ecdf0-74ea-4008-a911-cb719e6c9abe)


but on 0613 did not work. Tried everything for 2 days... no luck.


Cant get a heartbeat from Jnano on ttl-usb or telem2, telem3. 
tried different connectors. 
tried various settings in mavlink (screenshot: win11 qgc via tele radio).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/504241f3-8796-462a-a054-e0da005de187)

also tried using pi5. 
same problem.. no heartbeat.
used various cables, usb, ftdi adapters.
no luck. 

<br>

## 24.0612 Nano seems to work on (slim phone) battery power 

@ ~3-4 meters, ~11 fps (good enough for flight test)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/066c5a18-ccb0-46ec-8d10-98f724cbcded)


![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4cbf1612-1de7-4df4-b407-7230315d4b43)


<br>

## 24.0610 Nano recognizes person and modifies PX4 flight mode

win11: mode = stabilize (link via wireless telem)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ffb370e3-4926-472e-8673-71ce3f537421)

nano camera (920s) recognizes person (at ~22 frames/sec @ 1080x720 (!) :)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/34405a52-2aae-4c37-8029-15cdba3fc684)

nano changes the FC mode to land (screenshot from win11: mode = land)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b1319cf5-0149-49c4-9d9c-1fe919a64c14)

setup (could use RC to change modes, start a flight mission (no props, but motors spin), etc)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/101d960c-4fcb-43ac-a52f-1bb5df2962af)


Now need to 
- 3 Figure out how to power Jnano (own battery or split from drone battery?)
- 4 start up procedure

then plan to test (very simple test)
- 1 copter flies simple mission.
- 2 I walk in front of camera, jnano recognizes me, and commands copter to land




## 24.0610 tt16 try HITL w/ pymavlink (failed)

trying hitl with jnano object recog + pymavlink changing the flight mode to land. so many problems... 
- 1  i was trying to run mavproxy while running the pymavlink. i think thats a  no no. did not realize it until late.
- 2 thats caused because i was using both usb ports (top and side)... and internally apparently these use same hardware.
- 3 hitl requires the usb, and the usb (ttl) is the only reliable connection i have so far. 
- 4 so i need to find an other way to connect. (telem2, etc). 
- 5 or just go to SITL (which is probably good enough).



<br>

## 24.0609 Object detection using Jetson Nano + logitech 920s camera

person detected at 22 fps :)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/77eb8622-2d47-4f93-9652-c988c5d81521)



![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/9348a6f5-6869-4dd5-bff1-e69589abc498)

[step by step doc (my test)](https://docs.google.com/document/d/1ElHSIn1wKxLFrstDzSmmiO_sTtMrIPCT/edit?usp=drive_link)


<br>

## 24.0609 Switching pixhawk flight modes via pymavlink program on JNano

[Test document](https://docs.google.com/document/d/1ccjOOJCxbzmLXJ7gts9NyyDBL8HMHLHP)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/82602433-cd47-461a-a498-783aba80b1ed)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/6cf35bdb-e3a2-4c54-ab70-80414b060cad)



Switch between RTL and land works.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ae8d9e01-d149-4da6-86cf-f889f38e8f57)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/288f2aab-9a38-4558-8a77-b2417bd0a044)

Now need to 
- 1 add 920s camera to jnano (did this before).. or picam? (920s is usb connection.. simpler, good quality, but at distance?)
- 2 Add obj recog to Jnano (did this months ago)
- 3 Figure out how to power Jnano (own battery or split from drone battery?)
- 4 start up procedure

then plan to test (very simple test)
- 0 HITL test? (jmavsim... done this before)
- 1 copter flies simple mission.
- 2 I walk in front of camera, jnano recognizes me, and commands copter to land

mavlink links
  - https://mavlink.io/en/mavgen_python/
  - https://mavlink.io/en/messages/common.html

do with mavsdk in future?
  - https://mavsdk.mavlink.io/main/en/python/quickstart.html

<br>


## 24.0607 [Flawless first mission flight test for PX4 X500](2a.3-Pix-PX4-mission-test-flight)

Strange feeling after all the problems with the FPV drone :) .

[docx](https://docs.google.com/document/d/1QTMzZgpjy6Z1K_9o4BfTpAAmx3s8Xwc5)

[Video of mission plan flight (I flicked a switched and the copter did the rest by itself](https://drive.google.com/file/d/1wAwOtslBJI40Zr1tmWk_j1v63eGQvKlD/view?usp=drive_link)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/2b686d16-a422-432c-9c2d-46a3fc447074)


![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/746be019-72d3-43f6-b76b-e727f3a1828d)

<br>


## 24.0606 [Flawless (no crashes) maiden flight for PX4 X500](https://github.com/terrytaylorbonn/auxdrone/wiki/2a.2-Pix-PX4-second-outdoor-flight)

Making stupid mistakes with cheap FPV and then training on Liftoff simulator paid off. :)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/40954d33-1657-4e7e-956b-e18590594016)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f87da154-ee0e-48d0-b332-2e70bc4d6bf3)



[Video of loiter/hold + land in wind](https://drive.google.com/file/d/1vpM2oIKN95tgz7lNovNeswSDh1VA4rpL).



<br>


## 24.0606 [New wiki page about how to setup PI5/JNano for PX4 X500](https://github.com/terrytaylorbonn/auxdrone/wiki/6-Platform-3-Pixhawk6c-PX4-with-AI)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5a41dfc8-a29f-4e2e-9dfa-f6ac70f54f38)


<br>


## 24.0605 Pixhawk 6c drone (not touched in a month) still works :)


this works:
- motor test spin 
- take outside and get a gps lock
- rc inputs

See 
- [video](https://drive.google.com/file/d/1CiRPCQmWWr9ziAMhTEcSMKGtPXCD-MHB)
- 4b.5-11_config_pix_px4_(mine-works+mads)_v04_24.0505_0516_0605.docx @ [Gdrive](https://drive.google.com/drive/folders/104pkLrftQQUlhyl-oLAbFuMGUx39IbgD).


seems like everything need for test flight. but..
- but need to add legs.


rain today.. first attempt flight maybe tomorrow.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a02b5ad9-8074-4f81-bc7c-bf04bf1ce2ec)


 




<br>



## 24.0605 FPV drone is shot

tested this morning.. one motor messed up, flipped over and hit (wet) dirt. This will take some time to fix. time to switch to Pixhawk 6c drone.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/8d8f6c91-96f4-4ae6-8140-aab09d987aae)


<br>


## 24.0604 The laughably bad quality of the INAV mission implementation


[1a.5 Flight 5 (missions / flight modes)](https://github.com/terrytaylorbonn/auxdrone/wiki/1a.5-SBee-INAV-tuning-missions)


<br>


## 24.0604 Simulation with Liftoff

Click [Simulation video](https://drive.google.com/file/d/13xic4ta1rnqPwMTtw8K4Uwj2XosschiF/view?usp=drive_link) to see how I recommend to any beginner to train on Liftoff simulator.  For more info see [FPV simulators](https://github.com/terrytaylorbonn/auxdrone/wiki/FPV-simulators).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ab593f49-7e18-4b96-9e02-00038e9cfe52)


<br>


## 24.0603 drone flies good (phone [video of last part of RTH](https://drive.google.com/file/d/1uZPRV3h2o5oAtxDXFydky_33LaWY2Nqc/view?usp=drive_link)): Failsafe, Angle and RTH modes work

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4b8d1b96-9069-4f5c-857c-49f8d7ad2e67)


*Training with the simulator + working angle mode made it much more relaxing flying (under control)*.

MODES tested:
- 1 Beep OK
- 2 Failsafe (land) OK
- 3 Nav poshold.. seemed to start rocketing into space again.. FAILED?
- 4 NAV RTH (return to home) OK
- 5 Angle OK (Great)
- 6 Nav WP (waypoints, mission) TOMORROW.. not enough battery and gps blinking strange... will try mission tomorrow.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5ff25d73-2c25-4564-8107-8f07886ba782)

VTX tx wire came loose.. cheap wires (SBEE wires)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/70788c9c-1f51-4a98-9ff9-18b45c12db33)



<br>


## 24.0603 speedybee junk vtx

[1a.3d SBee VTX tests 24.0603](https://github.com/terrytaylorbonn/auxdrone/wiki/1a.3d-SBee-VTX-tests)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/3e459e51-96b2-4f98-9841-df58e736c03f)


<br>


## 24.0602 was able to set zeus vtx band/channels using rc (1) switch, (2) lua, (3) sticks

[1a.3b-Smart-audio#setting-levels-band--works-240602-using-tx12-lua-and-switch](1a.3b-Smart-audio#setting-levels-band--works-240602-using-tx12-lua-and-switch)

switch 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ac529b64-d3dd-41c3-902a-1eb6ff3fa4f3)

lua 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a59d0d77-134b-4423-a625-15d4a493620c)  

sticks 

[1a.3c VTX control in OSD](https://github.com/terrytaylorbonn/auxdrone/wiki/1a.3c-VTX-control-OSD)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/6f32005a-aa27-47d0-a29f-1720511be211)


<br>


## 24.0602 Added a new part to this wiki: [X Special projects](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-X-Special-projects) 24.0602

Right now only contains 2 sections:
- [X.6 Stealth (wired comms)](https://github.com/terrytaylorbonn/auxdrone/wiki/5.6-Stealth). The idea is to have a drone that makes no wireless comm emissions.
- [X.2 ESP32 Radar](https://github.com/terrytaylorbonn/auxdrone/wiki/X.2-ESP32-Radar). Not sure about this.. Just discovered today. Seems to be a way to discover those (uavs) around you if they have the same equipment? Or is it like real radar?

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/62ade22b-cc82-4826-97c5-1bca431940b4)

<br>


## 24.0601 Cheapo VTX works! (I bought it to verify my SBee VTX failed) 

[1a.3 Flight 3 (video)](https://github.com/terrytaylorbonn/auxdrone/wiki/1a.3-SBee-INAV-video)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/579eb0b3-c1e0-4e44-8fde-1325fff93ac6)




<br>


## 24.0601 Getting ready to test [INAV mission flight](1a.5-SBee-INAV-tuning-missions) (not this weekend... bad weather)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/11f6dce8-3e2f-4377-bab7-14790fc7960d)



<br>


## 24.0601 I finally started honing drone flying skills on a simulator

Liftoff was $20 very well spent. See [FPV-simulators](FPV-simulators).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4ebbf6fb-30fe-4e08-a60c-54902ff37e22)

<br>


## 24.0531 [INAV xplane HITL only works for plane (not copter)](https://github.com/terrytaylorbonn/auxdrone/wiki/1a.5-SBee-INAV-tuning-missions#inav-xplane-hitl-only-works-for-plane-not-copter)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e0fb40f4-f77f-4c87-89b9-009c11976602)




<br>


## 24.0531

[Why INAV climbs rapidly in Altitude Hold mode?](https://www.youtube.com/watch?v=aE5oVbBtlig). This video explains why in one of my first flights when I took off the copter shot up into the sky, straight up?? There is an error in the flight algorigthms in INAV?

<br>


## 24.0530 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/1924a6a1-72c0-4a71-8b00-2fce9554848c)



<br>


## 24.0529 successful several-minute flights, several crashes, copter still works

([details](1a.4-SBee-INAV-carbon-frame))

i am starting to appreciate how flying an FPV is like learning to drive a car. when i first learned to drive, i could not keep the car going straight, was constantly correctly the steering wheel. braking was a challenge. i hated it... moving a ton of steel down the road at 100 km/h was not fun. but after a while you subconciously learn to make inputs that smooth out movements. 

same with flying a drone. except
- you are in air (more complex)
- crashing wont kill you (if the copter does not crash into you)

crashed several times.. battery thrown off, 2-3 zipties broken that held it in place. but the copter still works. impressive. 
today was the first day i could hold it in the air for a few minutes and move around.. just now starting to get used to the sticks.
just like when i first started drive a car.
**i have now learned respect for the skills of good copter pilots**. 
amazing that these aspects for first pilots are never discussed by the experts.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/21f85b35-6df2-411c-a9aa-84973d5a7a9e)







<br>


## 24.0527 Ready for flight test with new carbon frame 

(I added a piece of plywood down the middle to mount the GPS and RX on (so that its not so crowded).  For [flight 2 (outside)](https://github.com/terrytaylorbonn/auxdrone/wiki/4a.8-Flight-2).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7ea53364-9088-431a-b7f0-5e1a90907310)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/0764112e-a02f-43c4-8619-0e478a27d51e)  

<br>


## 24.0524 First fairly useful version of the [shopping list](https://github.com/terrytaylorbonn/auxdrone/wiki/Shopping-list) posted.

<br>


## 24.0521 Added my first tech overview (*[7a Tech overviews](https://github.com/terrytaylorbonn/auxdrone/wiki/7a-Tech-notes)*). 

These tech overviews will explain tech concepts behind major copter subsystems that the experts never explain (or problems/issues they conveniently ignore when telling you how easy things are).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b54aec24-4921-4b40-bad8-5a67ea101687)


<br>


## 24.0520 SBee/INAV first (outdoor, untethered) flight is a success! 

See [4a.5 Flight 1 (outside)](https://github.com/terrytaylorbonn/auxdrone/wiki/4a.5-Flight-1).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7ac5360f-5de3-401d-8801-923d66735d40)   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ee90344f-b6bf-4f55-9fdc-da8352043af2)
 
<br>


## 24.0515 Created page [Part 7 Config files](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-7-Config-files). 

Describes types of config files that will be stored on the [gdrive](https://drive.google.com/drive/folders/1R1ARg4jw0iTMR_6UeNNsEmrSWqSzS_05). These files are the critical result of configurations, but for some reason the experts rarely talk about them. File types include .hex, .bin, .yml, .etx, .txt.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7442baf9-9b35-4523-8999-0c9f1ba05cd9)


<br>


## 24.0514 Updated [The AI part](https://github.com/terrytaylorbonn/auxdrone/wiki/The-AI-part) 

with a unique definition of AI for the the ZiptieAI project.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f598ae27-feb7-4402-b15e-c8223ab903b0)

<br>


## 24.05 Started to build/modify/understand the messaging chain for PX4 drone 

(goal is, among other things, "stealth" drone (all comms over wire, no wireless xmissions... see [5.6 Stealth (wired comms)](https://github.com/terrytaylorbonn/auxdrone/wiki/5.6-Stealth))):
- *24.0511 Built edgtx (rc firmware). Goal is to understand how RC comms with FC (via Rx). See [5.5 PA5 RxTx dev](https://github.com/terrytaylorbonn/auxdrone/wiki/5.5-TxRx-dev)*.
- *24.0505 Ran my first px4 mod. Tested on Pixhawk 6c. See [5.2 FC FW dev](https://github.com/terrytaylorbonn/auxdrone/wiki/5.2-FC-firmware-dev).*
- *24.05 Built PX4 (firmware). Tested on Pixhawk 6c. See [4b.4 PB4 Firmware build](https://github.com/terrytaylorbonn/auxdrone/wiki/4b.4-Firmware-build-6c)*.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5b9e4f1b-162b-420c-9389-2e73ede69d62)

<br>


## 24.04-05 Built and kitchen flight tested my 2 test platforms:
- *24.0507 Installed INAV on SpeedyBee F405 and completed "kitchen table flight test". See [4a.5 SpeedyBee F405v3 config](https://github.com/terrytaylorbonn/auxdrone/wiki/4.5a-SpeedyBee-F405v3-config).*

- *24.0415 Installed Betaflight (BF) on SpeedyBee F405 and completed "kitchen table flight test" (my very first build). See [4a.5 SpeedyBee F405v3 config](https://github.com/terrytaylorbonn/auxdrone/wiki/4.5a-SpeedyBee-F405v3-config).*



![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/c9cd3113-1937-4e86-96af-f959df6ae49e)

- *24.0422 Installed PX4 on Pixhawk 6c and completed "kitchen table flight test". See [4b.5 Pixhawk 6c config](https://github.com/terrytaylorbonn/auxdrone/wiki/4b.5-Pixhawk-6c-config).*

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5edb83ca-52c7-4f23-99f4-18741ee2286c)

<br>

------------------


<br>

## 24.0622 mission test #2

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5f0946b9-8656-465a-babb-22dd93bbf757)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f205f909-bafe-4232-9015-36b525ac8211)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/1c08d748-c020-4c29-bf79-d511624279b1)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/1638e824-a8e7-48ae-bfff-905772c98983)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7c8d16e9-0105-4add-857c-ee17d7b38c79)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/2db0df23-b51e-4011-9d7d-b73ab23adf4d)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5054d1a6-2965-4347-989b-7d968a4b9875)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/9b7b3eb0-3cca-4ac9-a2c6-069d0c6a70f5)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ad718b3e-f628-4cf9-92fe-82f8eaf8858e)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e8eb99c6-5b42-4e3a-a03d-d074a23263f5)

download from vehicle

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/73da8fbf-4729-42b6-adf3-a98bc4d2a48d)



{
    "fileType": "Plan",
    "geoFence": {
        "circles": [
        ],
        "polygons": [
        ],
        "version": 2
    },
    "groundStation": "QGroundControl",
    "mission": {
        "cruiseSpeed": 15,
        "firmwareType": 12,
        "globalPlanAltitudeMode": 1,
        "hoverSpeed": 5,
        "items": [
            {
                "autoContinue": true,
                "command": 178,
                "doJumpId": 1,
                "frame": 2,
                "params": [
                    1,
                    1.34112,
                    -1,
                    0,
                    0,
                    0,
                    0
                ],
                "type": "SimpleItem"
            },
            {
                "AMSLAltAboveTerrain": null,
                "Altitude": 3.07848,
                "AltitudeMode": 1,
                "autoContinue": true,
                "command": 22,
                "doJumpId": 2,
                "frame": 3,
                "params": [
                    0,
                    0,
                    0,
                    null,
                    39.2906189,
                    -85.21254549999999,
                    3.07848
                ],
                "type": "SimpleItem"
            },
            {
                "AMSLAltAboveTerrain": null,
                "Altitude": 3.1089599999999997,
                "AltitudeMode": 1,
                "autoContinue": true,
                "command": 16,
                "doJumpId": 3,
                "frame": 3,
                "params": [
                    5,
                    0,
                    0,
                    null,
                    39.290677441725286,
                    -85.21242845493745,
                    3.1089599999999997
                ],
                "type": "SimpleItem"
            },
            {
                "autoContinue": true,
                "command": 178,
                "doJumpId": 4,
                "frame": 2,
                "params": [
                    1,
                    1.430528,
                    -1,
                    0,
                    0,
                    0,
                    0
                ],
                "type": "SimpleItem"
            },
            {
                "AMSLAltAboveTerrain": null,
                "Altitude": 3.1394400000000005,
                "AltitudeMode": 1,
                "autoContinue": true,
                "command": 16,
                "doJumpId": 5,
                "frame": 3,
                "params": [
                    5,
                    0,
                    0,
                    null,
                    39.29051529181098,
                    -85.2124325814585,
                    3.1394400000000005
                ],
                "type": "SimpleItem"
            },
            {
                "autoContinue": true,
                "command": 178,
                "doJumpId": 6,
                "frame": 2,
                "params": [
                    1,
                    1.4752319999999999,
                    -1,
                    0,
                    0,
                    0,
                    0
                ],
                "type": "SimpleItem"
            },
            {
                "AMSLAltAboveTerrain": null,
                "Altitude": 0,
                "AltitudeMode": 1,
                "autoContinue": true,
                "command": 21,
                "doJumpId": 7,
                "frame": 3,
                "params": [
                    0,
                    0,
                    0,
                    null,
                    39.290568,
                    -85.2125471,
                    0
                ],
                "type": "SimpleItem"
            }
        ],
        "plannedHomePosition": [
            39.29059337396191,
            -85.21254665630224,
            297
        ],
        "vehicleType": 2,
        "version": 2
    },
    "rallyPoints": {
        "points": [
        ],
        "version": 2
    },
    "version": 1
}


<br>

## 24.0621 mission test new

mission start 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/2866607f-bd1b-4aac-abc7-1221f4c4207d)

takeoff

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/6afa33bb-8082-43d3-bde3-a16f4a528f77)

waypoint (3)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4ebe15ad-00a1-4501-92d5-7b9dd84be454)

waypoint (5)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/69abcf3b-aefb-4ab3-b7c2-de13efa9f75c)

land

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/2cd61d84-96f4-4df6-a1bd-84da0f6bc7df)

#### mission_new_7-8ft_24.0621_1439.plan

{
    "fileType": "Plan",
    "geoFence": {
        "circles": [
        ],
        "polygons": [
        ],
        "version": 2
    },
    "groundStation": "QGroundControl",
    "mission": {
        "cruiseSpeed": 15,
        "firmwareType": 12,
        "globalPlanAltitudeMode": 1,
        "hoverSpeed": 5,
        "items": [
            {
                "autoContinue": true,
                "command": 178,
                "doJumpId": 1,
                "frame": 2,
                "params": [
                    1,
                    2.2352,
                    -1,
                    0,
                    0,
                    0,
                    0
                ],
                "type": "SimpleItem"
            },
            {
                "AMSLAltAboveTerrain": null,
                "Altitude": 2.16408,
                "AltitudeMode": 1,
                "autoContinue": true,
                "command": 22,
                "doJumpId": 2,
                "frame": 3,
                "params": [
                    0,
                    0,
                    0,
                    null,
                    39.290618958778154,
                    -85.21254559958125,
                    2.16408
                ],
                "type": "SimpleItem"
            },
            {
                "AMSLAltAboveTerrain": null,
                "Altitude": 2.49936,
                "AltitudeMode": 1,
                "autoContinue": true,
                "command": 16,
                "doJumpId": 3,
                "frame": 3,
                "params": [
                    2,
                    0,
                    0,
                    null,
                    39.290644090845596,
                    -85.21245626221605,
                    2.49936
                ],
                "type": "SimpleItem"
            },
            {
                "autoContinue": true,
                "command": 178,
                "doJumpId": 4,
                "frame": 2,
                "params": [
                    1,
                    2.3246080000000005,
                    -1,
                    0,
                    0,
                    0,
                    0
                ],
                "type": "SimpleItem"
            },
            {
                "AMSLAltAboveTerrain": null,
                "Altitude": 2.5298400000000005,
                "AltitudeMode": 1,
                "autoContinue": true,
                "command": 16,
                "doJumpId": 5,
                "frame": 3,
                "params": [
                    3,
                    0,
                    0,
                    null,
                    39.29053454640151,
                    -85.21245748652615,
                    2.5298400000000005
                ],
                "type": "SimpleItem"
            },
            {
                "autoContinue": true,
                "command": 178,
                "doJumpId": 6,
                "frame": 2,
                "params": [
                    1,
                    2.369312,
                    -1,
                    0,
                    0,
                    0,
                    0
                ],
                "type": "SimpleItem"
            },
            {
                "AMSLAltAboveTerrain": null,
                "Altitude": 0,
                "AltitudeMode": 1,
                "autoContinue": true,
                "command": 21,
                "doJumpId": 7,
                "frame": 3,
                "params": [
                    0,
                    0,
                    0,
                    null,
                    39.29056800942455,
                    -85.21254710190264,
                    0
                ],
                "type": "SimpleItem"
            }
        ],
        "plannedHomePosition": [
            39.290618958778154,
            -85.21254559958125,
            null
        ],
        "vehicleType": 2,
        "version": 2
    },
    "rallyPoints": {
        "points": [
        ],
        "version": 2
    },
    "version": 1
}


## 24.0621 mission test old

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/197e053e-9e03-4b57-b976-5db1baa666d5)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/2f15abb5-f7da-4e2f-b70d-d439b28f400a)

uploaded

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4b4cb27a-b507-4d26-8528-fc48332c73b7)



#### mission_24.0607_1838pm.plan

{
    "fileType": "Plan",
    "geoFence": {
        "circles": [
        ],
        "polygons": [
        ],
        "version": 2
    },
    "groundStation": "QGroundControl",
    "mission": {
        "cruiseSpeed": 15,
        "firmwareType": 12,
        "globalPlanAltitudeMode": 1,
        "hoverSpeed": 5,
        "items": [
            {
                "autoContinue": true,
                "command": 530,
                "doJumpId": 1,
                "frame": 2,
                "params": [
                    0,
                    2,
                    null,
                    null,
                    null,
                    null,
                    null
                ],
                "type": "SimpleItem"
            },
            {
                "autoContinue": true,
                "command": 178,
                "doJumpId": 2,
                "frame": 2,
                "params": [
                    1,
                    5,
                    -1,
                    0,
                    0,
                    0,
                    0
                ],
                "type": "SimpleItem"
            },
            {
                "AMSLAltAboveTerrain": null,
                "Altitude": 3.0510480403900146,
                "AltitudeMode": 1,
                "autoContinue": true,
                "command": 22,
                "doJumpId": 3,
                "frame": 3,
                "params": [
                    0,
                    0,
                    0,
                    null,
                    39.2906012,
                    -85.212526,
                    3.0510480403900146
                ],
                "type": "SimpleItem"
            },
            {
                "AMSLAltAboveTerrain": null,
                "Altitude": 3.060192108154297,
                "AltitudeMode": 1,
                "autoContinue": true,
                "command": 16,
                "doJumpId": 4,
                "frame": 3,
                "params": [
                    4,
                    0,
                    0,
                    null,
                    39.290656299999995,
                    -85.2124032,
                    3.060192108154297
                ],
                "type": "SimpleItem"
            },
            {
                "autoContinue": true,
                "command": 178,
                "doJumpId": 5,
                "frame": 2,
                "params": [
                    1,
                    2.414016008377075,
                    -1,
                    0,
                    0,
                    0,
                    0
                ],
                "type": "SimpleItem"
            },
            {
                "AMSLAltAboveTerrain": null,
                "Altitude": 3.0662879943847656,
                "AltitudeMode": 1,
                "autoContinue": true,
                "command": 16,
                "doJumpId": 6,
                "frame": 3,
                "params": [
                    6,
                    0,
                    0,
                    null,
                    39.2904809,
                    -85.2124006,
                    3.0662879943847656
                ],
                "type": "SimpleItem"
            },
            {
                "autoContinue": true,
                "command": 178,
                "doJumpId": 7,
                "frame": 2,
                "params": [
                    1,
                    2.5034239292144775,
                    -1,
                    0,
                    0,
                    0,
                    0
                ],
                "type": "SimpleItem"
            },
            {
                "AMSLAltAboveTerrain": null,
                "Altitude": 0,
                "AltitudeMode": 1,
                "autoContinue": true,
                "command": 21,
                "doJumpId": 8,
                "frame": 3,
                "params": [
                    0,
                    0,
                    0,
                    null,
                    39.2905595,
                    -85.21252319999999,
                    0
                ],
                "type": "SimpleItem"
            },
            {
                "autoContinue": true,
                "command": 20,
                "doJumpId": 9,
                "frame": 2,
                "params": [
                    0,
                    0,
                    0,
                    0,
                    0,
                    0,
                    0
                ],
                "type": "SimpleItem"
            }
        ],
        "plannedHomePosition": [
            39.29087099617688,
            -85.212526,
            297
        ],
        "vehicleType": 2,
        "version": 2
    },
    "rallyPoints": {
        "points": [
        ],
        "version": 2
    },
    "version": 1
}












<!-- ==================================================================================================
## After 7 months, I've almost reached my main goal :)

In late 2023, I started with drones by doing [total simulation](Part-1-Total-simulation) (it was winter). The key part of that youtube tutorial was the [object recognition mission](1.3a-Sim-AP-AI-yolo-obj-recog), in which the sim copter recognized a person and landed to give the person assistance. 




![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/2b4062ac-4a24-4ea1-8f61-fe6ed403ea0f)

- It took me a long time to get that tutorial series running (that tutorial back then was at the beginning of this wiki; now its at the end). But it was part of the inspiration to name my project ZiptieAI (it was the "AI" part; the "Ziptie" part was from Ukrainian drones). 
- And that tutorial was key to reach my main goal: (1) To build a ("intelligent", "autonomous") drone that would fly a mission (a pre-defined path) until it object-recognized a person and landed. And with the latest progress on 24.0609-10, I am almost there. 
- I spent the last 5 months working my way to that goal slowly, step by step, because I had two other goals along the way:
  - (2) Figure out (and document) the entire "tech journey" required to reach goal (1). The details, step by step, so that I could easily replicate.
  - (3) To build a conceptual summary of the entire process (that, surprisingly, I never found during my drone studies). 

I will visit Ukraine in early July, so I am trying to get goal (1) accomplished before then. The real challenge right now is figuring out how to power the Jetson Nano. 

<br>

------------------
================================================================================================================= -->


