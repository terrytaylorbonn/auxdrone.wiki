24.0624 *(tried to make sense of this chaos... the most important doc is the 4.4-2 = 5.2-1_modify...(mine works) 0513 that has "hello sky" (search "nsh> px4_simple_all"))*

[Gdrive](https://drive.google.com/drive/folders/1UB0YYRwvOiypQgdH-G6jRY56FckDb3-2)

This part describes how to dev (modify) the firware
- 14.1 (5.1) STM32 tools
- 14.2 (4.4,5.2) PX4 build/dev
- 14.3 AP dev (nothing) ?? (no Gdrive docs)

Note: Probably would NOT dev (modify) the FPV FW, but its mentioned here for completeness (there are no Gdrive docs)
- 14.4 INAV dev (nothing) ??
- 14.5 BF dev (nothing) ??


<!-- 0622 several of these links no longer belong here.
24.0528,0612
- ?? [5.1 STM32 tools](https://github.com/terrytaylorbonn/auxdrone/wiki/5.1-STM32-tools)
- [5.2 FC firmware dev](https://github.com/terrytaylorbonn/auxdrone/wiki/5.2-FC-firmware-dev) 24.0512
- [5.3 FC firmware APIs](https://github.com/terrytaylorbonn/auxdrone/wiki/5.3-FC-firmware-APIs)
- [5.5 TxRx dev](https://github.com/terrytaylorbonn/auxdrone/wiki/5.5-TxRx-dev) 24.0512
- [5.6 Stealth (wired)](https://github.com/terrytaylorbonn/auxdrone/wiki/5.6-Stealth)
MERGED THE FOLLOWING
- MERGE  - [5.1 STM32 tools](5.1-STM32-tools)
- MERGE  - [4.4 Firmware build](4.4-Firmware-build) 
- MERGE  - [5.2 FC firmware dev](5.2-FC-firmware-dev) **24.0512** 
-->

-----------------------------------

# 14.0 what about these 8_eth_drone docs??

For details see the following docs on my Gdrive [8_eth_drone](https://drive.google.com/drive/folders/1XhYtd5LolvhXh7U9fOOmTGYEgGunSxJY) (these docs became part of a new project 8_eth_drone).

<!-- ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/568adccc-e3fb-4d77-84e3-8236b5280e3f) -->

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5eaaae80-f258-4d32-ad3a-e7f9e8c36cca)


----------------------------------

# 5.1 STM32 tools

The following are my main testing notes for STM tools. ([Gdrive folder](https://drive.google.com/drive/folders/1D5M0QgHdxAefAlYKGQsw_JuxuggetWDP)):

- **1_stm_v03_24.0430.docx**. 


![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/24c9b126-c913-477c-a6f6-c3ae97c2a805)


------------------------

[Gdrive](https://drive.google.com/drive/folders/1WlY6zvOpCwWWgh_mhLvZRCXwSPR9WZ7B).

How to build the firmware 
- 4.4-1_BUILD_FW_(overview, notes, theirs, etc)_v01_24.0430.docx
- 4.4-2_BUILD_PX4_UBU_(mine-works)_v04_24.0512.docx
- 4.4-X_px4_firmware_reinstall_24.0328.docx



[Gdrive](https://drive.google.com/drive/folders/1WlY6zvOpCwWWgh_mhLvZRCXwSPR9WZ7B).

24.0517

all builds (px4, BF, ardu, etc) all in one file now 4.4-1_build_fw_(all)_v02_24.0430_0517.docx

Hello sky, etc... new modules.. this is all in mission platform dev 5.2_ files.

xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# 4.4 Firmware build

How to build the firmware

with different modules included
First build (this actually includes the "hello sky" custom mod... but just building the firmware would be the same... just leave out the "hello sky" stuff... need to modify this doc later to show just building with specified modules, not creating new modules (not sure if this makes sense :) ) ):

4.4-2_BUILD_PX4_UBU_(mine-works)_v04_24.0512.docx

-------------------------------


24.0528 I hate it when this happens, but i am kind of lost on this page... these file.
I was going to have FC FW dev in several sections, but moved it all here 
(new use not want to do firmware dev).

after i get the copters all flying (sbee -- inav, bf, (AP); pix -- px4, (ap)),
then come back to this section to clean all this up.
i think the idea is all fw dev in one place. 

--------------------------------------------------- 

# 5.2 FC firmware dev


24.0508 TERRY: here focus on modifying PX4 firmware. 

<br>

24.0505 got my first px4 (px4 = copter firmware) custom module working 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b6f129fa-d2da-48f9-87ae-d073227965f2)

see
- ([Gdrive](https://drive.google.com/drive/folders/1D5M0QgHdxAefAlYKGQsw_JuxuggetWDP)) 
5.2-1_MODIFY_PX4_UBU_(mine-works_v04_24.0512.docx (added hello sky)

my goal in new few months is to
- make more px4 mods (small ones) to understand how it works. 
- focus on understanding mavlink/mavsdk, uart interfaces, etc
- goal is (among other things) stealth mode (control drone over a wire, no wireless xmissions)


 - 5.2b_4.4-1_build_fw_(all)_v02_24.0430_0517.docx




<br>
<br>

#### this came from 4.4 

[Gdrive](https://drive.google.com/drive/folders/1WlY6zvOpCwWWgh_mhLvZRCXwSPR9WZ7B).

How to build the firmware

- 4.4-1_BUILD_FW_(overview, notes, theirs, etc)_v01_24.0430.docx
- 4.4-2_BUILD_PX4_UBU_(mine-works)_v04_24.0512.docx
- 4.4-X_px4_firmware_reinstall_24.0328.docx
- [Gdrive](https://drive.google.com/drive/folders/1WlY6zvOpCwWWgh_mhLvZRCXwSPR9WZ7B).

24.0517

all builds (px4, BF, ardu, etc) all in one file now 4.4-1_build_fw_(all)_v02_24.0430_0517.docx

Hello sky, etc... new modules.. this is all in mission platform dev 5.2_ files.

xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

How to build the firmware

with different modules included First build (this actually includes the "hello sky" custom mod... but just building the firmware would be the same... just leave out the "hello sky" stuff... need to modify this doc later to show just building with specified modules, not creating new modules (not sure if this makes sense :) ) ):

4.4-2_BUILD_PX4_UBU_(mine-works)_v04_24.0512.docx


<br>
<br>



#### === clean this up later ==================================


ardu?

can you do this for 
- BF
- INAV


DISTILL THIS >>>>>>>>>>>>>>>>>

For details see the following docs on my Gdrive [8_eth_drone](https://drive.google.com/drive/folders/1XhYtd5LolvhXh7U9fOOmTGYEgGunSxJY) (these docs became part of a new project 8_eth_drone).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5e1d58f7-1043-4429-974f-7d7cb61431f9)

--------------------------------------------

Nothing (there are no Gdrive docs) yet for the following topics (Probably would NOT dev (modify) the FPV FW, but its mentioned here for completeness ).

# 14.3 AP dev (nothing) 

# 14.4 INAV dev (nothing) 

# 14.5 BF dev (nothing) 




