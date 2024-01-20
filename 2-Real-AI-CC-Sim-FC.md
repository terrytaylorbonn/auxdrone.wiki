There are several Gdrive documents (2a_ai-nvidia_sim-fc_.docx, etc) that describe how to configure AI object recognition for a **real AI CC** with a **real camera** (PI camera or Logi 920s) (the sim CC/camera used in [1 Sim all](1-Sim-all) were just crude approximations). But you still test against a **sim FC**.

The goal is to test the AI algorithms / Pymalink programs as much as possible without using a real FC (drone) or real flight testing. And it seems to be doable. How I tested this was (1) fly sim FC, (2) stand in front of the camera, (3) the CC recognizes that I am human and (4) sends a MAVlink flight command to the sim FC (in this example to land, which the sim FC did). I will get pics of the whole process next time I do it.

The following shows the real cameras (PI camera, Logi 920s) and real CC's (PI4, Jetson Nano).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/fab53696-0d04-4130-9731-0db1e93a1393)

The following shows the sim FC setup.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/7ec81205-facd-4c9e-bee8-c7b21b79f2a5)
