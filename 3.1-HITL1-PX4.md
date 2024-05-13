Part 3 is **HITL (hardware in the loop) simulation** (part 1 was total sim (connections were TDP, UDP, USB, etc) and part 2 was AI algorithms). 

This Part 3 section **3-1 for PX4 firmware** (I am using Pixhawk 6c). The focus is on
- jMAVsim flight testing (emulation of the missing copter HW)
- while (from #1-4) increasing the amount of real HW (without actual building the copter (that's part 4)

This page summarizes main test stages (latest first) *(this is my own conceptual approach... I could very well be mistaken in my assumptions)*:

- **#4 Final HITL test** using the max possible of 
  - Real HW
  - Flight ready wiring
- **#3 Flight ready wiring**. Finding how to flight-ready conect HW components (also explore Win11, Ubuntu test connections). I am new to this, so its messy learning experience :) .
- **#2 Jetson Nano Object recognition sends land command to Pixhawk 6c FC**. To #1 add Nano + camera. Nano object_recognizes a person (me), then (via UDP) using Pymavlink sends Mavlink command to force land the copter.
- **#1 HITL on PX4 (firmware) / Pixhawk 6C (hardware) using jMavSim + QGC**. Ubuntu runs copter frame + world sim with real 6c (FC). Ubuntu connected to 6c via USB. Shown in the following diagram.

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/6c630a93-9cec-4e7f-bd62-4a784d264c00)






### #4 Final sim test (only a 1 page draft doc for now)

The #4 goal is sim flight testing using HW2 (the battery + power distribution (PD) module (**part of the copter frame kit**)). At this point (24.0320), much of this is a guess. But I think something like following diagram. See doc [3.1-4_hitl1_px4_nano-6c_final_testing_v01_24.0320.docx](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4c4e1035-2881-4702-b2d6-3c9b19fadf62)




### #3 Flight ready wiring for HW1 (24.0318)

Determine actual flight wiring that works. And test. This is turning out to be more difficult than I thought. All I have gotten working so far between the Nano and 6c is [ Nano dev kit USB <> 6c USB TTL port (on front of device) ]. See section *"7.4b nano usb <> 6c usb ttl W/ Generic USB (WORKS!!) 24.0318"* in doc [3.1-3_hitl1_px4_nano-6c_connection_v15_24.0320.docx](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4d0d726c-97e4-4aee-8207-7a3f24a24f91)






### #2 Jetson Nano Object recognition sends land command to Pixhawk 6c FC (24.0315)

Verify that Nano/camera object recognition and Pymavlink flight commands (Mavlink) work.

For details and notes see [3.1-2_hitl1_px4_nano+camera+objrecog_vxx_24.xxxx.docx](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/8091adba-829b-4057-9098-f5741d8d242f)





### #1 HITL on PX4 (firmware) / Pixhawk 6C (hardware) using jMavSim + QGC (24.0306)

HITL + jMAVsim work on my new Pixhawk 6c! For details and notes see [3.1_hitl1_px4_v06_24.0306.docx](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b98d7520-0fb7-4821-8e43-531afca382c6)

<br/>
<br/>






### NOTES ===================================

https://discuss.ardupilot.org/t/pixhawk-led-definitions/1139/3 

The LEDs are

FMU PWR = Flight management Unit Power
FMU B/E = FMU Processor in Bootloader mode (flashing) or Error (Steady)

I/O PWR = Input/ Output Power
I/O B/E = I/O processor in Bootloader mode (flashing) or Error (Steady)

ACT = Activity (a flashing heartbeat) indicating everything is ok

I’ll get that added to the documentation


#### PX4 

**https://docs.px4.io/main/en/assembly/quick_start_pixhawk6c.html**

https://docs.px4.io/main/en/assembly/quick_start_pixhawk6c.html

https://docs.px4.io/main/en/airframes/airframe_reference.html

#### Ardupilot

https://ardupilot.org/copter/docs/advanced-pixhawk-quadcopter-wiring-chart.html

https://ardupilot.org/copter/docs/common-telemetry-port-setup.html 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/d66129e5-16af-4c4e-8544-7e98b24a4501)

#### Holybro 

https://holybro.com/products/pixhawk-6c

https://docs.holybro.com/autopilot/pixhawk-6c

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/e0328323-340a-43de-a215-258780f667a4)

**https://docs.holybro.com/autopilot/pixhawk-6c/sample-wiring-diagram**

https://docs.holybro.com/autopilot/pixhawk-6c/download (Pixhawk 6C CAD 3D File)

--------------------------------------------

https://www.reddit.com/r/diydrones/comments/11e11um/how_do_i_connect_the_receiver_airspeed_sensor_and/
