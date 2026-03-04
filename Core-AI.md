26.0304 [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)

<br>

GPT summary: 
- This section investigates the fundamental mechanisms that produce intelligent behavior in modern AI systems.
- Concepts are paired with minimal reproducible demos designed to isolate specific architectural capabilities.

<br>

MY summary: The goals of this section (v1 26.0304) is to

  - 1 Explain core AI [concepts](https://github.com/terrytaylorbonn/auxdrone/wiki/The-UFA-(the-core-AI-concept)-explained). What are the binary computations/algorithms required to make an application worthy of the label "AI inside"?
  - 2 Create the simplest possible "AI inside" [demos](https://github.com/terrytaylorbonn/auxdrone/wiki/Core-AI-demos) (test on my laptop and upload to my Github).  

    <img width="115" height="93" alt="image" src="https://github.com/user-attachments/assets/56b0b452-d302-4c57-a25c-d38adabd359d" />



The inspiration for this section was 100% my own. GPT provided assistance and confirmation of my ideas. The inspiration for the expression "AI inside" came from "Intel inside". GEMINI:


<img width="606" height="165" alt="image" src="https://github.com/user-attachments/assets/d612552b-70e7-4ef5-b7fe-e466e54c0cba" />

<br> <br> 

------------

<br> <br> 

On 26.0303 after endless long chats with GPT we came to the conclusion that UFA and "intelligence" are not exactly the same. For details see docx [#601_core_AI_demos_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO).

<img width="188" height="114" alt="image" src="https://github.com/user-attachments/assets/55f09786-2544-4f76-9d89-debe060f9efb" />

So the following text was removed from the main wiki page. 

### **The most important AI concept**  
is the [UFA (universal function approximator)](https://github.com/terrytaylorbonn/auxdrone/wiki/The-UFA-(the-core-AI-concept)-explained), **the source of the I in AI**. A transformer (TF) neural network (NN) inside an LLM can accept previously unseen combinations of tokens and still produce a correct response (most of the time). This is made possible by TF UFAs (and a few other GPU-based components). However, this power comes from probability and approximation, not exact computation. That means it can sometimes fail, even when the input is valid. Deterministic functions do not fail in this way, but the must be programmed (not trained) and the range of valid inputs is much more restricted. *In the diagrams on this wiki, the light bulb icon marks where “intelligence” occurs — either from a a GPU-based UFA NN (my focus) or a CPU-based deterministic function (to me calling this AI is stretching things a bit too much).*


<img width="198" height="153" alt="image" src="https://github.com/user-attachments/assets/8be69ae3-7f0a-426e-9097-c825e6195872" />

<br> <br> 

