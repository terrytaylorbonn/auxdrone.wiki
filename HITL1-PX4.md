24.0320 TERRY: This page is WIP and will be shortened greatly soon.

The diagram below summarizes the components and connections for HITL. 
- Core components are 
  - FC (Pixhawk with PX4 firmware)
  - Nano (CC, the AI computer with its AI camera)
- Almost all real components are used (the goal is to test real components and connections without flight as much as possible):
  - Those not in the simulation box can be tested real for flight simulation.
  - The real frame (with PD, ESCs, motors, and battery) and real sensors (GSP, inertial) could be non-flight tested (power up, etc; tie the frame down to avoid takeoff).
  - The real battery and PD (power distribution) could be tested for real during flight simulation (TERRY: PUT THESE IN OWN BOX).
- The connections 
  - In part 1 everthing was simulated (connections were TDP, UDP, USB, etc). 
  - In part 2 the focus was on AI algorithms (camera was connected via USB).
  - In this part 3 the real flyready platform connections need to be made (not always simple).


![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b809f00a-d601-4aa9-9661-88193283ec42)


This page sections:

- **#3b Final sim test**. 
- **#3a Flight ready wiring**. (was "Nano <> 6c connection (wiring)"). Exploring the various options to connect Nano and 6c (also explore Win11, Ubuntu connections). I am new to this, so its messy learning experience :) .
- **#2 Jetson Nano Object recognition sends land command to Pixhawk 6c FC**. To #1 add Nano + camera. Nano object_recog's a person (me), then (via UDP) using Pymavlink sends Mavlink command to force land the copter.
- **#1 HITL on PX4 (firmware) / Pixhawk 6C (hardware) using jMavSim + QGC**. Ubuntu runs copter frame + world sim with real 6c (FC). Ubuntu connected to 6c via USB.

### #3b Final sim test

The #4 goal is power-on testing of a completely wired and ready to fly system (the next step is flight testing). At this point (24.0320), much of this is a guess. But I think 
- Assemble the complete drone. 
- Complete HW2 and HW3 wiring. 
- Power on with battery.
- No flight sim (for one thing, inertial and GPS would give false data). 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/dbaaa0ec-c61e-4d4b-81f2-1aaa4a1f88bd)



![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/735b4b56-c352-47b0-b171-b9e31c180124)

xxxx

### #3a Flight ready wiring (24.0318 )

Determine actual flight wiring that works. And test.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/aa6dc0c6-db9e-48ab-93f7-c301f8dde748)

Goal is Nano_J41_or_USB <> 6c_TELEM2_or_USB-TTL. But *I want to avoid 6c_J41_or_USB <> 6c_USB-C because I want to use the 6c_USB-C for the Ubuntu<>6c HITL connection.* Description of attempted solutions below. For details and notes see [3.1-3_hitl1_px4_nano_6c_wiring_v10_(deleted_shopping)_WIN11_24.0318.docx](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/964e89d4-76d9-4cb9-8963-0c67876a4404)

My attempted solutions (this is all new to me):
- For #1 the 6c<>Ubuntu connection was USB (a standard USB-C on side of 6c). 
- For #2 the Nano joined used Nano<Wifi>Ubuntu_QGC. Works, but cant do this on a real copter. 
- For #3 I am trying to make a direct **Nano(devkit)<>6c** connection. 
  - Try-1 (FAILS): **NanoDK J41 <> 6c TELEM2 TTL**. Could not get it to work. 
  - Try-2 (WORKS): **Win11 <> Nano J41**. Shows that J41 works. "The J41 UART is a 3.3V TTL signal. An easy way to communicate with the UART from another computer is via a TTL to USB Serial Cable. In the video, we use an Adafruit USB to TTL Serial Cable – Debug / Console Cable [954] available from Amazon. Most computers have a USB port, just plug the cable into the USB port."  https://jetsonhacks.com/2019/10/10/jetson-nano-uart
  - Try-3 (TODO): **Nano J41 <> xx** 

### #2 Jetson Nano Object recognition sends land command to Pixhawk 6c FC (24.0315)

Verify that Nano/camera object recognition and Pymavlink flight commands (Mavlink) work.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/8091adba-829b-4057-9098-f5741d8d242f)

For details and notes see [3.1-2_hitl1_px4_nano+camera+objrecog_v16_24.0315.docx](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t).

My long term goal is an intelligent AI drone. The drone follows a flight plan or is flown manually. The drone has a companion computer (Nano) and camera. When the drone recognizes an object, it takes specific action (maybe asking the operator first, as in this demo). This demo is close to that goal. It misses that goal in the following ways

- It has a real FC (flight controller), but the world and the copter frame/motors are simulated (jMAVsim).
- The connection Nano <> FC (the nano sends flight commands to the FC in response to recognized object) is via wifi/router/eth-cable/qgc. Got my wiring kit (and RC) from Amazon yesterday, so will wire the Nano to the FC soon. 

Near term future plans:
- Tinker with this setup (*this simple demo was a proof-of-concept, and a complicated setup... tinkering is not easy; I was getting ~20 FPS on Nano, but took 2 mins to get the object recog running*).
- Hard wire Nano to FC.
- More AI algorithm study/testing (lot of work).
- Build that first copter (the long awaited goal). Problem is that is just after Chinese New Year, and the frame I wanted to buy is sold out (waiting...).

I planned to do this on PI4/5 (not the Nano). But my PI4 is too slow, and the PI5 is not ready for prime time (no sound, does not work with cameras, etc).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/8c0ae669-b399-461b-bae5-e2fb1d82603e)

Setup (1 green camera, 2 grey Nano, 4 yellow QGC on Ubuntu, red Pixhauw 6c FC).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/29f2aca5-f4bd-4241-bc24-e96b02fa949c)


![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/1f55ac52-3973-46a5-8953-30b2f799a98c)

<br/>


### #1 HITL on PX4 (firmware) / Pixhawk 6C (hardware) using jMavSim + QGC (24.0306)

Test that jMAVsim works with the FC.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/b98d7520-0fb7-4821-8e43-531afca382c6)

HITL sim works on my new Pixhawk 6c! For details and notes see [3.1_hitl1_px4_v06_24.0306.docx](https://drive.google.com/drive/folders/1p_Nu2yNrNx5v5-_LWFJyY8Qkz2Y951_t).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/2e46a82c-61a5-4f26-932f-711eceb3a54e)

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
