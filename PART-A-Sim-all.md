("Part A Total simulation")

In this part all components are simulated (including the world). This kind of simulation is valuable because
- The flight computer (FC) controls all surfaces (just the rotors). Simple Mavlink commands are sent to FC to fly the copter. Therefore copter reaction to flight commands can be simulated accurately.
- Ground control stations (QGC, MP) are computer based anyway.
- The CC (mission, companion computer) runs several protocols (ROS, MAVROS, MAVLINK, MAVPROXY) that can be simulated accurately.

Part A ([Gdrive folder](https://drive.google.com/drive/folders/1O9oCog6AdZLO7T58Yyv8QL_9fuow7yXT)) describes the following:

- [Total sim concepts](Total-sim-concepts)
- [P1 core](Total-sim-P1-core)
- [P2 ROS node mission](Total-sim-P2-ROS)
- [P3 AI autonomous](Total-sim-P3-AI-autonomous)
- [P4 swarms](Total-sim-P4-swarms)
- [P5 Flight planners](Total-sim-P5-flight-planners)

For now, this follows a [video series put together by Eric from Intelligent Quads 4 years ago](https://www.youtube.com/playlist?list=PLy9nLDKxDN683GqAiJ4IVLquYBod_2oA6). It was quite a challenge following his videos/documents, but I can't imagine how I could have made such fast progress without his series. My plan is to gradually replace his old steps (including C++) with updated material (and Python).

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/0b74d59e-0916-4d7f-82c7-e5a98e572014)


