24.0626 (v1 24.0521)

<!--
- [FULL LIST for Sbee/INAV](https://github.com/terrytaylorbonn/auxdrone/wiki/FPV-tech-overviews)
- [Full list for Pixhawk/PX4](https://github.com/terrytaylorbonn/auxdrone/wiki/Pix-tech-overviews) 
Tech overviews will explain tech concepts behind major copter subsystems that the experts never explain (or problems/issues they conveniently ignore when telling you how easy things are).  
-->

[Gdrive](https://drive.google.com/drive/folders/1R1ARg4jw0iTMR_6UeNNsEmrSWqSzS_05)

Right now there is only 1 tech overview doc (eventually I plan to write about 10 tech overview docs that describe the core 10 subsystems that you need to setup to get a full-featured working drone): 
- **0.3_#5_tech_overview_RC-RX-FC_v04_24.0525.docx.** Describes the entire signal flow from the RC sticks/switches (inputs/mixes/outputs) to the movement/mode commands in the FC. This is the first tech overview. I wrote after spending weeks trying to understand the settings for inputs, mixes, outputs for edgetx tx12. After I finally figured it out,  I simply could not believe that in all the tutorials (youtube videos, etc), not a single expert explained how this really works. This tech note explains. Explains the chaos of the RC UI design.

(main diagram for 7a_tech_overview_#5_RC-RX-FC_.docx)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a87a549f-7c8a-46ef-995d-86b8e9458aac)


----------------------------------


## MODES

PDF list of all flight modes
https://www.rcgroups.com/forums/showatt.php?attachmentid=11240541
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4ad5b867-b109-49c0-b95e-2897fbeb1a93)

A Guide For Newbies - Setting Up Modes and Switches for iNav
[Mr.D - Falling with style](https://www.youtube.com/@MrD)
https://www.youtube.com/watch?v=6aMzKn1R6gE 

Receiver, Failsafe & Modes | INAV on a FPV drone tutorial
[FPV University](https://www.youtube.com/@FPVUniversity)
https://www.youtube.com/watch?v=HkTqgtXIHmQ

------------------------

I spent a lot of time confused by basic FPV drone concepts. Only to discover that my confusion was because the basic tech concepts were explained rather "sparingly" (if at all) by the experts and product docs (that I found). So on 24.0520 I started writing my own tech concept overviews.

As of 24.0522, the only tech overview I have written is "#5 RC <> RX <> FC" ([7a_tech_overview_#5_RC-RX-FC_v02_24.0522_.docx](https://drive.google.com/drive/folders/1R1ARg4jw0iTMR_6UeNNsEmrSWqSzS_05)). I was totally confused by the RC/RX configuration docs. I spent perhaps in total a week in confusion trying to figure things out. I was confused because of complex UI designs, incorrect terms, and Youtube expert videos that never explained the basic concepts.  My doc (draft) explains the entire comm chain from the RC buttons/display to the FC.

The docs/diagram listed below basically show the 10 tech configurations. Note the following:
- Dont underestimate the complexity of #1 frame and #2 battery; I did). 
- One reason I first used a plywood frame becomes apparent in the diagram below, namely all components (except the ESC under the FC) are clearly visible and accessed easily).<br>


Tech overviews for each flight:
- Flight 1
  - #1 Frame
  - #2 Battery
  - #3 PC <> FC/ESC. STM, configurator, esc-configurator.
  - #4 FC <> ESC -> motors
  - #5 RC <> RX <> FC ([7a_tech_overview_#5_RC-RX-FC_v02_24.0522_.docx](https://drive.google.com/drive/folders/1R1ARg4jw0iTMR_6UeNNsEmrSWqSzS_05)).
  - #8 Modes (basic)
- Flight 2
  - #6 GPS -> FC
  - #8 Modes (advanced)
  - #9 Mission plan
- Flight 3
  - #7 Camera -> FC -> VTX -> Goggles
- Flight 4 (you dont need to do this)
  - #10 Advanced 
    - Tuning (Eztune, PID tuning, advanced tuning, motor mixer, logging, mixer), 
    - Programming
    - Adjustments, alignment tool, 
    - LED strip, sensors, tethered logging, blackbox.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/d2dca60e-be29-42ce-9801-6a3356dc892c)

<br>
<br>

---------------------------
<br>
<br>
<br>


### NOTES

#### inav versions

[INAV 7 Ferocious Falcon](https://www.youtube.com/watch?v=8Q8t_KwlSAQ) [FPV University](https://www.youtube.com/@FPVUniversity)

[Ardupilot vs Betaflight and INAV](https://www.youtube.com/watch?v=s-xxiiP7oik) [FPV University](https://www.youtube.com/@FPVUniversity)


#### 1 Frame
#### 2 Battery
#### 3 PC <> FC/ESC. STM, configurator, esc-configurator.
#### 4 FC <> ESC -> motors

#### 5 RC <> TX <> FC

**[(mr.d 3ya) Connecting the receiver and setting up in iNav](https://www.youtube.com/watch?v=0JPc7RROnY4&t=166s)

#### 6 GPS to fc

#### 7 Camera -> FC -> VTX -> Goggles

#### 8 modes

[(p360) INAV 7 Quad Setup: full 'step by step' guide and flight demo of POS HOLD and GPS RTH!](https://www.youtube.com/watch?v=7Z8QPXio-i8&t=929s)




#### 9 missions

[(p360 2yago) How to setup and fly INAV 3.0 Missions (including POI!)](https://www.youtube.com/watch?v=aL1M88YLpOg)


**[(mr.d 10monthsago) (HITL) Setting up and flying Waypoint Missions in INAV](https://www.youtube.com/watch?v=5TFfkJmNmhY)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/cf3dc82e-825c-4c0e-922d-d1cf39de89a7)

[(p360) Flying INAV Missions on your Quad](https://www.youtube.com/watch?v=f-VKuvcnVgs&t=55s)

[(p360 2ya) INAV 4.0 Multi-missions: How to create, upload and select multiple missions!](https://www.youtube.com/watch?v=J6UBai-OIYQ)



#### 10 advanced 

##### programming

[INAV: Programming Tab](https://www.youtube.com/watch?v=FmPt-wcT5MM) [DontEverGrowUp](https://www.youtube.com/@DontEverGrowUp)
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/d4652ddd-0d13-4848-923e-372ef209f679)

[(fpv uni 4yago) INAV is a PLC now? You Too Can Program INAV](https://www.youtube.com/watch?v=kmRSIfI_h7M)



