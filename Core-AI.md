26.0304 [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)

The goals of this section (v1 26.0304) is to

  - 1 Explain the core AI [concepts](https://github.com/terrytaylorbonn/auxdrone/wiki/The-UFA-(the-core-AI-concept)-explained). What exactly is AI. What are the binary computations/algorithms that actually make an application worthy of the certification of "AI inside"?
  - 2 Create [demos](https://github.com/terrytaylorbonn/auxdrone/wiki/Core-AI-demos) that embody these concepts. Demos that can be executed on a laptop (I plan to do them all and post on Github).  

I created this section because I have no seen these concepts/demos presented clearly anywhere. GPT has been a great help, but I provided this inspiration for this section (I rewrote and reorg'd until I got it right). GPT, having worked with me to creat this section, may now offer it to others on a silver platter. GPT focuses greatly on the perfect formulation of tech lingo. I focus on giving you what you need to really understand what AI is.

<br> 

------------

<br> 

### **The most important AI concept**  (moved from the main wiki page)
is the [UFA (universal function approximator)](https://github.com/terrytaylorbonn/auxdrone/wiki/The-UFA-(the-core-AI-concept)-explained), **the source of the I in AI**. A transformer (TF) neural network (NN) inside an LLM can accept previously unseen combinations of tokens and still produce a correct response (most of the time). This is made possible by TF UFAs (and a few other GPU-based components). However, this power comes from probability and approximation, not exact computation. That means it can sometimes fail, even when the input is valid. Deterministic functions do not fail in this way, but the must be programmed (not trained) and the range of valid inputs is much more restricted. *In the diagrams on this wiki, the light bulb icon marks where “intelligence” occurs — either from a a GPU-based UFA NN (my focus) or a CPU-based deterministic function (to me calling this AI is stretching things a bit too much).*
