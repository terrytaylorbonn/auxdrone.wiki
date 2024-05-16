Surprisingly I have seen almost no focus on config files in documentation and youtube videos. Understanding these files and keeping backups of successful configs (I would think) are very important. Not sure yet... this is a WIP.

The goal of this part is to
- Eplain what all the possible config files are (my best guess is below)
- Collect files for SBEE F405 and Pixhawk 6c (diagram below does not include 6c)
- Store files regularly on the [gdrive](https://drive.google.com/drive/folders/1R1ARg4jw0iTMR_6UeNNsEmrSWqSzS_05) (these files may be referenced through the wiki docx's, but the idea is to store them centrally; mark them with the date/time)

<!--
*It is not the goal of this part to explain how to down/upload, flash, etc these files.*
-->

The following is a list of all possible config files (see diagram below):
- 1 RC (Tx)
  - 1.1 backup (hex, bin)
  - 1.2 lua
  - 1.3 model (yaml)
  - 1.4 edgetx (custom build)
    - 1.4.1 fw
    - 1.4.2 companion
    - 1.4.3 simulation
    - 1.4.4 lib build       
- 2 Rx ? (set bus type in RC?)
- 3 STM32 
  - 3.1 FW (firmware)
    - 3.1 PX4
    - 3.2 Ardu
    - 3.3 BF
    - 3.4 INAV
  - 3.2 Params
    - 3.2.1 PX4
    - 3.2.2 Ardu
    - 3.2.3 BF
    - 3.2.4 INAV
- 6 GNSS (GPS) ??
- Video 
  - 7 Camera ??
  - 8 VTX 
  - 9 VRX (video receiver) ??
  

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/9d564972-f2ce-4dfe-b83a-15bb209d24f3)


(v01 24.0515)
