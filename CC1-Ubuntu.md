
![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/228b11bb-513e-411b-a1f9-a8f6a67dae8a)

In response to AI output, the **real CC** Pymavlink Python program sends **flight control commands** (Mavlink) to the **sim FC**. The sim FC/copter response will be very similar to that of a real FC/copter (the objective is to test the Python program).  

The goal is to test the AI algorithms / Pymalink programs as much as possible without using a real FC (drone) or real flight testing. And it seems to be doable. How I tested this was (1) fly sim FC, (2) stand in front of the camera, (3) the CC recognizes that I am human and (4) sends a MAVlink flight command to the sim FC (in this example to land, which the sim FC did). I will get pics of the whole process next time I do it.

The following shows the sim FC setup.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7ec81205-facd-4c9e-bee8-c7b21b79f2a5)
