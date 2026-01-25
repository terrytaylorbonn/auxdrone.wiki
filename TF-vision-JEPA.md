26.0125 [terrytaylorbonn@gmail.com](mailto:terrytaylorbonn@gmail.com), [linkedin.com/in/terry-taylor-biz](https://www.linkedin.com/in/terry-taylor-biz), [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), [Git](https://github.com/terrytaylorbonn?tab=repositories)

<br><br>

### THIS IS THE VIDEO I HAVE BEEN LOOKING FOR
A Universal Theory of Brain Function
[Artem Kirsanov](https://www.youtube.com/@ArtemKirsanov)
https://www.youtube.com/watch?v=iPj9D9LgK2A
<br>
<img width="360" height="200" alt="image" src="https://github.com/user-attachments/assets/04ad6085-8daa-4b85-bcd2-c911e045e30f" />


<br><br>

What are State Space Models? Redefining AI & Machine Learning with Data

[IBM Technology](https://www.youtube.com/@IBMTechnology)
https://www.youtube.com/watch?v=HbZD0XoN5fc
<br>
<img width="200" height="110" alt="image" src="https://github.com/user-attachments/assets/a0ff2b3e-610a-45cc-9469-c9b25c6ca6fb" />
<br>
<img width="400" height="80" alt="image" src="https://github.com/user-attachments/assets/f7313c40-6c72-4e02-9d1e-8bbd0d03d972" />

<br><br>

ML Foundations for AI Engineers (in 34 Minutes)
[Shaw Talebi](https://www.youtube.com/@ShawhinTalebi)
https://www.youtube.com/watch?v=BUTjcAjfMgY

<br><br>

# ZAI 2.3 TF vision (JEPA)

--------------

<br> 


## [#500_jepa_part1_2.3_tf_vision_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)

First JEPA demo doc. 

### Ch 10 Demo 10a describes a demo for Planning in Latent Space with JEPA

The goal of this demo is to show that a JEPA world model can support planning directly in latent space.
Images are encoded by I-JEPA, a latent dynamics model predicts how the latent state evolves under actions, and a planner searches over action sequences to reach a goal.

- Train: 10a1_train_toy1d_predictor_TRICK.py learns <img width="132" height="32" alt="image" src="https://github.com/user-attachments/assets/349b4574-2523-4d1f-a293-ac880877cb8e" />
- Plan: 10a2_goal_conditioned_random_shooting_TRICK.py uses Random Shooting MPC to choose the best 10-step sequence

The resulting GIF shows the system moving from start → goal using only its latent world model, demonstrating the architecture behind JEPA-style model-based control.

<img width="160" height="143" alt="image" src="https://github.com/user-attachments/assets/be18c9af-307a-46eb-911d-26293ad43669" />





<br> 
