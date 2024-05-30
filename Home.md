ZiptieAI provides a lot of detailed instructions (shows you what I did) and conceptual guidance for building AI drones. ZiptieAI is a work-in-progress (WIP) that I started 6 months ago.

In particular, for first time drone builders, ZiptieAI provides detailed step-by-step hands-on instructions to
- Build/fly your first drones (a small FPV drone and then a larger AI drone)
- Add AI to the larger drone

The following is a quick intro to ZiptieAI and this wiki: 

<!-- - [The ZiptieAI project](The-ZiptieAI-project) -->
- [Project sites](Project-sites)
- [Wiki organization](Wiki-organization)
- [Why ZiptieAI?](Why-ZiptieAI)
- [Why the name ZiptieAI?](Why-the-name-ZiptieAI)

*Note: I keep rearranging the Git topics. And renaming Git pages is a bit complicated. So you may notice page headings that dont match the right column "TOC". I'll fix this later.*

<!-- 
<br><br>
=======================================

<br><br>
-->

#### Latest progress

24.0529

but i am appreciating now how flying an FPV is like learning to drive a car. when i first learn to drive, i could not keep the car going straight, constantly correctly the steering wheel. braking was a challenge. i hate it... moving a ton of steel down the road at 100 km/h was not fun. but after a while your subconciously learned to make inputs that smooth out movements. 
- as you start to stop, you let off the brake, you dont hold down the pedal until you stop fully.
- when you change lanes, you understand that the lane change itself will separate you more from the car in front of you.
- you make lane changes in a sine wave style... start off very little, in the middle most change, and at the end you taper off.
- you learn to "feel" the controls inputs, how to gentle give inputs, before they are needed, just like in changing lanes. 

its instinctive for humans to do this. I think maybe its can be defined as inputs to the following
- [Underlying dynamic system model](https://en.wikipedia.org/wiki/Kalman_filter)
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/560ef8d8-343b-4a31-8e92-c86a8a380687)

after.. crashed several times.. battery thrown off, 2-3 zipties broken that held it in place. but the copter still works. impressive. 
today was the first day i could hold it in the air and move around.. just now starting to get used to the sticks.
just like when i first started drive a car.
**i learned to respect the skills of good copter pilots**. 
amazing that these aspects for first pilots are never discussed by the experts like i just have.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/21f85b35-6df2-411c-a9aa-84973d5a7a9e)








24.0527 Ready for flight test with new carbon frame (I added a piece of plywood down the middle to mount the GPS and RX on (so that its not so crowded).  For [flight 2 (outside)](https://github.com/terrytaylorbonn/auxdrone/wiki/4a.8-Flight-2).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7ea53364-9088-431a-b7f0-5e1a90907310)  ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/0764112e-a02f-43c4-8619-0e478a27d51e)  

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







