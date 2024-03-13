
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/4e969858-3f7e-493d-8e7a-327b53e30b24)

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/228b11bb-513e-411b-a1f9-a8f6a67dae8a)


- **2_B1.2_ubuntu_haar_pymavlink_v27_24.0218.docx**. 24.0131-0202 (11MB). Haarcasades with Pymavlink used to control sim drone flight. **2_B1.1_ubuntu_haar_pymavlink_v26_24.0218.docx** has a lot more content (much of it junk) (26MB).

- **2_B1.3_ubuntu_mediapipe_pymavlink_v32_24.0218.docx**.

- **2_B1.4_mavlink_(anis)_v04_24.0218.docx**.



In response to AI output, the **real CC** Pymavlink Python program sends **flight control commands** (Mavlink) to the **sim FC**. The sim FC/copter response will be very similar to that of a real FC/copter (the objective is to test the Python program).  

The goal is to test the AI algorithms / Pymalink programs as much as possible without using a real FC (drone) or real flight testing. And it seems to be doable. How I tested this was (1) fly sim FC, (2) stand in front of the camera, (3) the CC recognizes that I am human and (4) sends a MAVlink flight command to the sim FC (in this example to land, which the sim FC did). I will get pics of the whole process next time I do it.
