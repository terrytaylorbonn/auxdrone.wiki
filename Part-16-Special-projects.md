24.0806 24.0712 (0624, v01 24.0602) 

24.0624 "16.1_" and "16.2_" added to gdrive file names.

[gdrive](https://drive.google.com/drive/folders/1xBfN6KBiBVqFI86-ckxt-OuqaRzE2iqg)


This part is for anything unusual (not AI related) to add to drone, such as "radar", wired comms, etc.


<!--
- MERGE  - [X.6 Stealth (wired comms)](5.6-Stealth) (crsf arduino) 
- MERGE  - [5.5 TxRx dev](5.5-TxRx-dev) 24.0512
- MERGE  - [X.2 ESP32 Radar](X.2-ESP32-Radar) 
- MERGE  - [X.3 OFlow, lidar, rangefinder](X.3-Optical-flow-lidar-range-finder) 
-->

-------------------


# 16.0 Fiber optic drone

https://www.forbes.com/sites/davidhambling/2024/08/02/german-jam-proof-fiber-optic-drone-testing-in-ukraine

![image](https://github.com/user-attachments/assets/4beab4bd-b7f8-4bd5-a3ea-5a5bb80f563c)


-------------------

# 16.1 (5.6) Stealth (wired)

<!-- originally here:
- [X.6 Stealth (wired comms)](https://github.com/terrytaylorbonn/auxdrone/wiki/5.6-Stealth). The idea is to have a drone that makes no wireless comm emissions. -->


This video talks about the importance in the future of operating drones under constant EW (electronic warfare) measures (jamming). The "wired" or "stealth" drone is all about avoiding wireless xmissions to
- avoid detection
- avoid jamming

Народний FPV — це добре, але де ДРОНИ ВІД ДЕРЖАВИ? | Берлінська, Чендеков

https://youtu.be/OWrkBHWd3gs?t=1908

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4abb8a90-430f-4a16-a7a8-c444a1cb34e9)

The following are my main testing notes for wired (stealth) connections on a drone. :

- 16.1_(5.6)-1_wired_pi5_cam_v14_24.0415.docx
- 16.1_(5.6)-2a_wired_uart_forward_rc_v03_24.0416.docx 
- 16.1_(5.6)-2b_wired_decode_uart_crsf_(vincent)_v01_24.0427.docx 
- 16.1_(5.6)-3_wired_pppd-ros2_v03_24.0420.docx
- 16.1_(5.6)-4_wired_mavlink_nano_6c_v22_24.0417.docx
- 16.1_(5.6)-5_wired_tx12_js_mp_sitl_6c_v02_24.0330.docx 


![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/fd63616c-963f-4684-970e-78a70f61c08d)


## should have used this?? 24.0712 

https://www.octanewireless.com/products/rf-over-fiber-products/ 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4bdf54c3-fcab-41e9-a765-a7295b0bbb60)




------------------------------------

# 16.2 (5.5) TxRx dev

Created 24.0512.

Modifying / dev for the TX(RC) RX (Tx12 FW, companion, etc).

- 16.2_(5.5)_build_edgetx_fw+companion+sim+lib_v03_24.0515.docx (was 5.5_build_edgetx_v02_24.0512.docx)

--------------------------------

# 16.3 (X.2) ESP32 Radar

(v01 24.0602)

<!-- originally here
- [X.2 ESP32 Radar](https://github.com/terrytaylorbonn/auxdrone/wiki/X.2-ESP32-Radar). Not sure about this.. Just discovered today. Seems to be a way to discover those (uavs) around you if they have the same equipment? Or is it like real radar?
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/62ade22b-cc82-4826-97c5-1bca431940b4) -->




## (22.0417 mr.d) Updating and setting up ESP32 Radar, previously iNav Radar 

https://www.youtube.com/watch?v=7_9vGOzqXAw&t=677s

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/f1935b8c-796e-49b0-8f8e-a39264ebcedd)



## INAV Radar LoRa based inter UAV communication

INAV-Radar is an addition to the [INAV](https://github.com/iNavFlight/inav) flight control software, it relays information about UAVs in the area to the flight controller for display on the OSD. INAV-Radar does this by using [LoRa](https://en.wikipedia.org/wiki/LoRa) radio to broadcast position, altitude, speed and plane name. It also listens for other UAVs so INAV OSD can display this information as a HUD.

https://www.rcgroups.com/forums/showthread.php?3304673-ESP32-Radar-for-INAV-(position-sharing-between-aircrafts)


![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/36ecb246-33e7-4f0a-97fc-df4be6fb0100)


### ESP32 with RCWL-0516 Microwave Radar Proximity Sensor (Arduino IDE)
https://randomnerdtutorials.com/esp32-rcwl-0516-arduino/

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/d14ab60b-69f6-40a4-bd49-9d071a655c29)


Microwave Radar Proximity Sensor vs PIR Motion Sensor

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/85705ccd-5b48-4bc4-96e3-b2b35f99ab2a)

Connecting the RCWL-0516 Microwave Radar Proximity Sensor to the ESP32

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/31387243-f5f1-4f27-b23a-c5fc34d9172b)

----------------------------------

# 16.4 (X.3) Optical flow lidar range finder

(24.0602 added)

<!-- originally here
- [X.3 OFlow, lidar, rangefinder](X.3-Optical-flow-lidar-range-finder) -->



Google "inav flow"

# Setup Optic Flow&Lidar(MTF-01) For INAV6 To Make Drones Hover And Fly Indoors Better

https://www.youtube.com/watch?v=bEKm-PGRnks

[MicoAir Tech](https://www.youtube.com/@MicoAirTech)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/27e3eecf-7a53-4667-9bcb-dc451bed53dc)



# optical flow

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/c3e8d1d3-ec2f-433f-808d-ae6b71313f69)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a14713ff-83bb-47c8-b847-895a0a7efc09)

# lidar

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/82ca4cf4-5488-4563-993b-6ca30e0afbb4)

# range finder ??


<br>
<br>
<br>

---------

## NOTES  for 16.1 stealth ########################################

#### CRSF for Arduino

https://github.com/ZZ-Cat/CRSFforArduino

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e513fe0f-0f53-427e-b22f-b7410ba07ae5)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/db007822-c904-4774-8efe-211041f47a97)



