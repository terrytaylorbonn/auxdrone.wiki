("Part A Total simulation")

In this part all components are simulated (including the world). This kind of simulation is valuable because
- The flight computer (FC) controls all surfaces (just the rotors). Simple Mavlink commands are sent to FC to fly the copter. Therefore copter reaction to flight commands can be simulated accurately.
- Ground control stations (QGC, MP) are computer based anyway.
- The CC (mission, companion computer) runs several protocols (ROS, MAVROS, MAVLINK, MAVPROXY) that can be simulated accurately.

Part A describes the following:

- [Total simulation concepts](Sim-concepts)
- [P1 core](1-Sim-all-P1-core) (core simulation)
- [P2 ROS node mission](1-Sim-all-P2-ROS-node-mission) (simple ROS node programming)
- [P3 AI autonomous](1-Sim-P3-AI-autonmous) (CC send FC flight commands based on (AI) processing of sensor input) 
- [P4 swarms](1-Sim-all-P4-other)

For now, this follows a [video series put together by Eric from Intelligent Quads 4 years ago](https://www.youtube.com/playlist?list=PLy9nLDKxDN683GqAiJ4IVLquYBod_2oA6). It was quite a challenge following his videos/documents, but I can't imagine how I could have made such fast progress without his series. My plan is to gradually replace his old steps (including C++) with updated material (and Python).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/0b74d59e-0916-4d7f-82c7-e5a98e572014)


