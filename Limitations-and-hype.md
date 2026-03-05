26.0306 [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)

<br>

Goal of this page is to explain what AI can not do. And to explain the hype and misconceptions.


<br>

TOC 
- 1 The limitations of AI
- 2 Common misconceptions in AI videos (3B1B, Welch, etc)

<br>


# 2 The limitations of AI

- You will only understand AI if you understand these limitations. That means understanding the core of how LLM AI works).
- Applications of AI based on misconceptions and hype are costly (and sometimes dangerous) to the end user (Elon Musk's much-hyped FSD is a prime example).

### 1.1 AI is not intelligent

The LLM TF basically implements a complex universal function approximator (UFA) that can 
- Input text that does not exactly match any text it was trained on and 
- Spit out valid response text (that is only 1 of an infinite number of possible valid responses).
This process is based on massive statistical analysis computation. That is why AI requires nuclear power stations, while your brain requires 20W. 

- The heart of an LLM is the transformer (TF). A TF is a UFA (universal function **approximator**) that produces outputs based on statistical analysis of inputs. While "approximators" have advantages, the drawbacks should be obvious.


### 1.2 Hype (AI is very useful, and very difficult to understand; that can be very profitable to a small group of people)

Note that AI gurus have spent a lifetime working on AI, and many stand to get rich from it. They answer to their stockholders. So they are motivated to say whatever it takes to the sell their product (makes sense). And their product is quite complex. But the basic concepts shown in this example (for GPT-3) are going to the same for even the latest LLM models. So it pays to understand the reality of AI.

AI hype started even before the semiconductor era. 70 years AI pioneers were "confident" (they knew better, and knew that their hype would fool the general public) that AI would surpass human intelligence in just a few years. 40 years ago my college classmates (engineering students) were making the same scam predictions. And so it is today. Below is my "spoiler alert" about the very significant (compared to real intelligence) limitations of the **revolutionary engineering marvel** that is man-made (artificial) "intelligence". 

- The comparison of AI "neurons" to animal brain neurons is misleading (and, in my opinion, intentionally so). I instead compare AI neurons to binary transistors (an analogy I am still working on).

- LLMs are programmed (not trained; they do not learn).


*Below: The UFA makes a bad approximation (marketing term:“hallucination”)*

<img width="252" height="198" alt="image" src="https://github.com/user-attachments/assets/b0ae67cf-8791-4135-b5ff-be6d4bbf95b7" />


<br><br>


# 2 Common misconceptions in AI videos (3B1B, Welch, etc)


On 26.0303 after endless long chats with GPT we came to the conclusion that UFA and "intelligence" are not exactly the same. For details see docx [#601_core_AI_demos_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO).

<img width="188" height="114" alt="image" src="https://github.com/user-attachments/assets/55f09786-2544-4f76-9d89-debe060f9efb" />

<br>


So the following text was removed from the main wiki page. 

### **The most important AI concept**  
is the [UFA (universal function approximator)](https://github.com/terrytaylorbonn/auxdrone/wiki/The-UFA-(the-core-AI-concept)-explained), **the source of the I in AI**. A transformer (TF) neural network (NN) inside an LLM can accept previously unseen combinations of tokens and still produce a correct response (most of the time). This is made possible by TF UFAs (and a few other GPU-based components). However, this power comes from probability and approximation, not exact computation. That means it can sometimes fail, even when the input is valid. Deterministic functions do not fail in this way, but the must be programmed (not trained) and the range of valid inputs is much more restricted. *In the diagrams on this wiki, the light bulb icon marks where “intelligence” occurs — either from a a GPU-based UFA NN (my focus) or a CPU-based deterministic function (to me calling this AI is stretching things a bit too much).*


<img width="198" height="153" alt="image" src="https://github.com/user-attachments/assets/8be69ae3-7f0a-426e-9097-c825e6195872" />


<br><br>



