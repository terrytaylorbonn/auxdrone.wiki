
Wiki sections
- [Intro](Intro)

- [Simulation concepts](Simulation-concepts). A detailed explanation (WIP, work in progress) of how it all works under the hood (the closest thing to a general intro tutorial I could find anywhere is a [4 year old youtube playlist from Intelligent Quads](https://www.youtube.com/playlist?list=PLy9nLDKxDN683GqAiJ4IVLquYBod_2oA6)). I am slowly putting the puzzle pieces together, decoding and documenting it all (I am working alone, with no assistance).   

- [PART A Total simulation](PART-A-Sim-all) ([Gdrive folder](https://drive.google.com/drive/folders/1O9oCog6AdZLO7T58Yyv8QL_9fuow7yXT)) (total simulation of the world and copter). This is the first step. A lot can be accomplished by simulating the entire system before building. 

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/6c31dafd-18ea-453c-85c3-c204379a1cec)

- [PART B Partial simulation](PART-B-Sim-partial) ([Gdrive folder](https://drive.google.com/drive/folders/1zuxBFoaMbzy6Vi3vsCh46byHGPoyA5BQ)) (using a real companion computer + peripherals with simulated copter frame / flight computer (FC) ). The CC and peripherals that perform the AI are very HW dependent. 

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/93641216-7793-4312-9f9d-6696520f056c)

- [PART C Complete mission platform](PART-C-Complete-mission-platforms) ([Gdrive folder](https://drive.google.com/drive/folders/1Xd_DuLefBJ383_ExNJQ241Bwuj7UqYn-)) (build a complete AI copter). Ordering parts, building, config flight params, flight testing, mission testing, etc. This step is actually not my focus (my focus is simulation and AI), so not in a hurry to build a platform (and its cold outside).

   ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a7d8ec13-2be8-4a01-8b40-ba49d6324e1b) 

  





This wiki has 3 main sections that correspond to the 3 main AI drone build processes 
- **[PART A Total simulation](PART-A-Sim-all)**. In part A all components (in grey and green box below) are simulated.
- **[PART B Partial simi / Real mission computer + peripherals](PART-B-Sim-partial)**. Only those components (in green box above) are simulated. When start dealing with AI, the CC HW, OS, version and the peripherals (cameras, resolution, etc) are all important, cant really simulate accurately. 
- **[PART C Complete mission platform](PART-C-Complete-mission-platforms)**. No simulation. Specific compenents, airframe, RC, sensors, etc. for specific mission.


The core focus is on the PART B AI (object recognition). 

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/35a6d180-e7c0-4aa0-a237-24e55bf671f2)



