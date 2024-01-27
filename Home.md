I am building an AI drone. This is the wiki (a work in progress) that 
- Provides an overview of the AI drone building process 
- References the .docx (MS Word) docs on my Gdrive (URL in the footer below) that provide the detailed instructions (and tech notes)

Note: See the bottom of page [Progress](Progress) for progress history. The latest entry is:
- 24.0127 3b_pymavlink_sim-fc_v21_24.0127 chapter "*24.0127-1 mavwp (WORKS!!)" shows pymavlink program that imports mission then runs a mission, making stops, land, continue, etc. 

"AI" drone means that the drone has a CC (companion computer) that performs AI (mainly object recognition) in flight on the camera output and issues  flight commands depending on the AI output. The following is a schematic of the Holybro drone that I plan to build and a screenshot from my simulation testing.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/a7d8ec13-2be8-4a01-8b40-ba49d6324e1b) ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/6c31dafd-18ea-453c-85c3-c204379a1cec)


The organization and structure of this wiki and the docs are my own. I learned how to build (simulated) AI drones by doing Youtube examples. 

Why "Aux"? In November 2023 I started talking with Auxiliumua.org (an American NGO) about the possibility of working on Auxilium drone projects in Ukraine. The company and the drone projects really intrigued me. Such a projecct would also be a good way to improve Linux, Python and C++ skills.
  
So I started to research and hack away. I had already started doing AI examples (openCV, TensorFlow, Pytorch, etc.) in September 2023. My notes (docs 7a/b, 8, 9) are available on my Google Drive @ [https://drive.google.com/drive/folders/1CkfDvKPW6hg2nCAZjw19lLWQYFIuOu6Q](https://drive.google.com/drive/folders/1CkfDvKPW6hg2nCAZjw19lLWQYFIuOu6Q). I had no previous drone experience, and I was working alone with only search engines, Youtube and StackOverflow for assistance. Detailed documentation is critical in such a situation. 

