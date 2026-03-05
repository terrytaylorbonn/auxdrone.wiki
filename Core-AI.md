26.0306 [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)

<br>

### GPT summary: 
- This section investigates the fundamental mechanisms that produce intelligent behavior in modern AI systems.
- Concepts are paired with minimal reproducible demos designed to isolate specific architectural capabilities.

<br>

### MY summary: The goals of this section (v1 26.0304) are to

- 1 Explain core AI [concepts](https://github.com/terrytaylorbonn/auxdrone/wiki/The-UFA-(the-core-AI-concept)-explained). What are the binary computations/algorithms required to make an application worthy of the label "AI inside"?
- 2 [Limitations and hype](https://github.com/terrytaylorbonn/auxdrone/wiki/Limitations-and-hype) (WIP)
- 3 Create the simplest possible "AI inside" [demos](https://github.com/terrytaylorbonn/auxdrone/wiki/Core-AI-demos) (tested on my laptop).  

    <img width="115" height="93" alt="image" src="https://github.com/user-attachments/assets/56b0b452-d302-4c57-a25c-d38adabd359d" />

<br>

### A lot of the inspiration for this wiki section
came from the recent Youtube video ["The Era of AI Warfare Begins"](https://www.youtube.com/watch?v=LAKY3Ewb3M0): 
- *"What would the world be like if the outcome of war no longer depended on the number of tanks, but on the speed of algorithm iteration? This video takes you behind the scenes to uncover the truth behind Operation Fury, the epic operation that shocked the world in 2026. We will dissect the Silicon Valley kill chain comprised of Palantir, OpenAI, SpaceX, and Anduril, to see how AI can compress 100 days of work into 90 minutes and complete global cross-domain command synchronization within 200 milliseconds. When Silicon Valley's "software thinking" collides with the steel behemoth of the Pentagon, this ultimate game of technological sovereignty, ethical red lines, and geopolitics officially ushers in a chaotic era where algorithms define power.*

AI can be used for such applications and perform so well not because AI has "intelligence" (it has none), but because AI implements UFAs (universal function approximators). **APPROXIMATORS** (AI algorithms can make a good output guess for an input combination it has never seen, based on a massive number of "training" input/ouput combinations that were used to program the AI model). AI can approximate any function, such as 
- #1 Based on inputs from sensors, what should be outputs to car controls (for self driving cars)
- #2 Based on sensor inputs, how should my home robot move its powerful arms and legs?
- #3 Based on input tokens, what should be the next token? (LLMs)
- #4 Based on all my sensor data and the mission goals, what weapon usage decisions should I make? (for Operating Fury)

Conclusions:
- Using an approximator for #1 and #2 can be fatal. And in this case such mistakes can not be tolerated. But that wont stop some snake oil salesman from trying to sell it to you.
- For #3 and #4 mistakes can be tolerated (even if fatal). These are suitable applications.

I am working hard to sift thru the hype of AI, and get to the gist of AI (see docx [#600](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), chapter "26.0305 all this “geometry” talk"). Its a work in progress.

<br>

### The inspiration for the expression "AI inside" 
came from "Intel inside". GEMINI:


<img width="606" height="165" alt="image" src="https://github.com/user-attachments/assets/d612552b-70e7-4ef5-b7fe-e466e54c0cba" />

<br> <br> 

------------

<br> <br> 

On 26.0303 after endless long chats with GPT we came to the conclusion that UFA and "intelligence" are not exactly the same. For details see docx [#601_core_AI_demos_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO).

<img width="188" height="114" alt="image" src="https://github.com/user-attachments/assets/55f09786-2544-4f76-9d89-debe060f9efb" />

<br>
<br>

So the following text was removed from the main wiki page. 

### **The most important AI concept**  
is the [UFA (universal function approximator)](https://github.com/terrytaylorbonn/auxdrone/wiki/The-UFA-(the-core-AI-concept)-explained), **the source of the I in AI**. A transformer (TF) neural network (NN) inside an LLM can accept previously unseen combinations of tokens and still produce a correct response (most of the time). This is made possible by TF UFAs (and a few other GPU-based components). However, this power comes from probability and approximation, not exact computation. That means it can sometimes fail, even when the input is valid. Deterministic functions do not fail in this way, but the must be programmed (not trained) and the range of valid inputs is much more restricted. *In the diagrams on this wiki, the light bulb icon marks where “intelligence” occurs — either from a a GPU-based UFA NN (my focus) or a CPU-based deterministic function (to me calling this AI is stretching things a bit too much).*


<img width="198" height="153" alt="image" src="https://github.com/user-attachments/assets/8be69ae3-7f0a-426e-9097-c825e6195872" />

<br> <br> 

