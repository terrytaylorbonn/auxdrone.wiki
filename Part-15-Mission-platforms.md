24.0714 (gdrive empty)

*I speak Russian/Ukrainian, Chinese, and German. I watch daily blogs about the Russia/Ukraine war and the impending China/Taiwan war in the regional languages. So much of the material (in the future) in this part might be in those languages. Youtube translate to the rescue!*

add? 
- airspace monitoring
- mapping 
- util inspection (ips?)
- public safety


In this part describe the construction of specific mission build platforms ([Gdrive](https://drive.google.com/drive/folders/158_a34is7AVfi7hRweCoC_W-FCPKO1f2)).

- 15.1 (6b.0a) (FPV) Minefield mapping
- 15.2 (6b.0b) (FPV) Stealth drone (burst comms)
- 15.3 (6b.1) (AI) Mine clearance
- 15.4 (6b.2) (AI) Target lockon

<!--
OLD 
This would use the tech intro'd in
- [Part 2 Real AI HW](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-2-Real-AI-HW)
- [Part 4 Basic platform build](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-4-Platform-build)
- Any required extra [advanced platform tech](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-5-Platform-advanced) (in this case infrared)
(These are just skeleton examples for now)
- [6b.1 Mine clearance](https://github.com/terrytaylorbonn/auxdrone/wiki/6b.1-Mine-clearance)
- [6b.2 Target lockon](https://github.com/terrytaylorbonn/auxdrone/wiki/6b.2-Target-lockon)
---------------
- MERGE  - [6b.0a (FPV) Minefield mapping](6b.0a-Minefield-mapping)  
- MERGE  - [6b.0b (FPV) Stealth drone (burst comms)](6b.0b-Stealth-drone-burst-comms)  
- MERGE  - [6b.1 (AI) Mine clearance](6b.1-Mine-clearance)  
- MERGE  - [6b.2 (AI) Target lockon](6b.2-Target-lockon)  
-->



<br>
<br>
<br>
<br>

==========================================================

# bloomberg drone video 24.0714

https://www.youtube.com/watch?v=dG5gbgknLAY

The Low-Budget Tech That Redefined Ukraine's Fight

[Bloomberg Originals](https://www.youtube.com/@business)

![image](https://github.com/user-attachments/assets/41b9e743-651e-47af-b510-a88c9a4c7ede)


### vyriy drones

https://www.facebook.com/vyriy.drone/

https://youtu.be/dG5gbgknLAY?t=237

![image](https://github.com/user-attachments/assets/67bcafd7-2d8b-47a4-a185-93e4caf6b6ce)


###  victory-drones.com

![image](https://github.com/user-attachments/assets/ee8c6f22-1f40-4f1b-a2df-40a1d1141aae)

### dronarnia, maxim sheremet

https://youtu.be/dG5gbgknLAY?t=377



![image](https://github.com/user-attachments/assets/e8bbeb3d-bb72-4b6d-a948-b303297ed8d7)

![image](https://github.com/user-attachments/assets/d3661fcf-2fd2-4571-950b-08d8368133e2)

### @9:00 dignitas


https://youtu.be/dG5gbgknLAY?t=553

![image](https://github.com/user-attachments/assets/944a5491-81d6-4f95-aac9-46e3b85b6030)


### @10:00 terminal autonomy aq 400 scythe

Francisco Serra-Martins, australia, 

![image](https://github.com/user-attachments/assets/a32462f4-8cd7-4805-9688-703b00b9d2a8)



https://youtu.be/dG5gbgknLAY?t=610

https://terminalautonomy.com/aq400-scythe/

![image](https://github.com/user-attachments/assets/6561fb45-484d-4181-b47e-68dd4d6d1edc)

![image](https://github.com/user-attachments/assets/2192eaee-c0dd-42fc-a40e-3cd860c5f782)

SEE SOURCE FOR BEWERBUNG

<!-- 
I am an American from Indiana. I will be in Kyiv next week.

My AI drone wiki (how I built my own) is @ https://github.com/terrytaylorbonn/auxdrone/wiki

I speak Russian (understand Ukrainian), Chinese, and German.

I am very interested in working in some capacity for TA in Ukraine, Eastern EU or USA.

Terry Taylor

![image](https://github.com/user-attachments/assets/5c98263f-8f04-41d3-a7ba-860f1dc891f2)

![image](https://github.com/user-attachments/assets/499878cc-7548-4a2a-b2ba-765f6720faa7)

-->

------------------------

# 15.0 RF OVER FIBER 24.0711

https://www.octanewireless.com/products/rf-over-fiber-products/ 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4bdf54c3-fcab-41e9-a765-a7295b0bbb60)

 

------------------------



# 15.1 (6b.0a) Minefield mapping

Use INAV missions to fly over a mine field.

Camera (infrared, thermal) takes pictures.

Something like that... something you do without a companion computer. 

### 24.0617 from militarny.. drone with detectors on it

https://youtu.be/6gnIvz4b7Qk 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/358b2e76-9a95-46f7-9314-d23076ec202c)

------------------------

# 15.2 (6b.0b) Stealth drone burst comms

24.0529

I was thinking about something like this:

Rather than a troublesome, cumbersome fiber link, you simply limited comms to small bursts.

This could maybe do with FPV? not sure...


---------------------------

#  15.3 (6b.1) Mine clearance

24.0508

An AI drone would
  - Detect warm objects (object detection) 
  - Recognize which objects are mines (object recognition)
  - Take any required action (autonomously) 

A real build for something like the following.

Feb 2024 one my favorite Taiwanese bloggers (Mark from "Mark Space") posted a (as usual technically excellent) video that kind of sums up the kind of stuff I wanted to learn to do with an AI drone. 

https://www.youtube.com/watch?v=L0LLey8mILc 

During the first 5 mins he focuses on drones in Ukraine. The following screenshot shows how mines give off heat at night more than earth (the FLIR image bright spots are mines). **The key requirements for this mission** are 
  - CC and camera (FLIR) that have the best price/performance (power usage needs to be within the limits of the drone/battery)
  - AI algorithm that provides best detection for this specific scenario with the limitations of the CC/camera (my need to try several at the field) 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a9d87f34-cecf-4889-a101-e14d2df32d15)

In the screenshot below note the red square. This is the mission map from the mission planner the soldier is using. This shows the flight path the drone will take.  

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/8d96ad39-6838-42bd-a79e-11adbde492d9)


   
------------------------------

# 15.4 (6b.2) Target lockon

TERRY: somethign that would lock on a target and pursue
(without requiring pilot).

A specific build.

This would use the tech intro'd in 
- [real ai hw](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-2-Real-AI-HW)
- [basic platform build](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-4-Platform-build)
- any required extra [advanced plaform tech](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-5-Platform-advanced)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/8461814e-a763-45ce-9a50-e89e7761ecd2)

----------------------

# other

## uashytech.com missions

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/3d357a5d-090c-44b0-8b14-44de094c85a5)

## inspiredflight

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/fa8b06e2-a9b5-46fc-9ed6-cfe8d8ef816e)








