26.0306 [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)

<br>



I love work that involves analysis, getting to the gist of complex topics.
But AI has been a hard nut to crack.
I am making progress, but still work to do.
*This page is a WIP; working notes are in [docx #600](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO).* 


<br>

This wiki page TOC **(currently 3 and 5 are kind of the same... they wont be after I clean them up)**
- 2 What is human intelligence? 
- 3 How LLM AI really works (GPT-3) (transformer (TF) basics). **AI LOGIC GATES.**
- 1 The last half century of development that has led to practical AI
  - 1.1 Binary computing based on integrated semiconductors
  - 1.2 AI based on binary computing
- 4 Why TFs can be used for many types of applications (not just for LLMs).
- 5 TF (GPT-3) algorithm details (my unique analysis). AI is computational binary algorithms. Therefore understanding AI requires a bit of effort. This section tries to minimize that effort.




<br>

# 2 What is human intelligence?

A mystery that is hosted/incarnated in the human brain. The most fascinating thing in the universe.

Human conversation is basically
- Input = hear or read words.
- Language = a very primitive inexact method of communicating thoughts, concepts, ideas.
- Each language has different structures for distilling / encoding meaning into written/audio form.
- You read words, you formulate thoughts, and you distill your response into language-specific text/words.

<br>
<br>

# 3 How LLM AI really works (GPT-3) (transformer (TF) basics). **AI LOGIC GATES.**

Describes my understanding of how (0) AH, (1) FFN h layer, and (2) FFN y output layer work
(inference and training). I am only concerning myself with the gist of whats going on.

0 Overview diagram
 
 
 
 
STEP 1 initial embedding
 
 
       
 
STEP 2 AH (NEEDS WORK)

 
       

QK + softmax determines what token’s (or maybe 2,3 tokens’ ) V will be added to the target token.
 
 
 
 
 
 

17.1.1

 
The box above for h1 (token t=1) is a simplification. Below explains in more detail (there are small errors (which are big errors when describing algorithms) that I still need to fix in both diagrams). Again, I found no similar diagram:
-	h1 (token t=1) modifies the contextual meaning of h2 (t=2) 
-	Q, K, V, are weights
-	K t=1 T (transpose) x Q t=2  =  C q=2,k=1 (C=context)
-	Cqk is the context relationship value
-	Softmax Cqk over all values of k<=t
-	Multiply x V t=1 
-	Result is the adjustment embedding vector 128x1 for t=2 AH1 from t=1
-	+= to the existing attention values 
-	Concatenate/project (mix the 96 heads for token (h)
         
For training. Softmax derivative determines loss slope.
 
STEP 3 FFN (overview)
 
       

Below shows how x1 (12288 scalars) is input to NN.
and y1 (12288 scalars) is the output.
In reality, there are x1… x12288 inputs to each h layer.
~49K (12288x4) total h layers (h1… h49152)
y1..y12288
this means a massive computational region. 

 >     =  
 
3.1 FFN h layer

3.1.1 each W determines the slope of line (goes thru origin) on plot
- x axis = x-in-1  (12288 total)
- y axis = h-out-1 (for x-in-1) (12288 total) 
 
 
 
3.1.2 training
Assume W = 0.5 is the best fit. Then 
as W goes to + infinity the square(slope) gets bigger.. 
as W goes  to – infinity then the square(slope) gets bigger (but not quite as fast)
these are the gradients.
 
 
3.1.3 bias 
All the 12288 gradients sum up linearly for an h neuron.
Bias is added to the sum. 
if bias = -2, the output I shifted right by 2.
this means that sum does not go positive until the output >2.
 
 
 
3.1.4 GELU (I am simplifying GELU here around 0)
GELU graph x axis is the the biased sum.
GELU graph y axis = h neuron final output (which = x)
 
 
 
3.2 FFN y (output) layer

3.2.1 each W determines the slope of line (that starts at origin) on plot
- x axis = h-in-1  (49k total)
- y axis = y-out-1 (for h-in-1) (49K total) 
 
 
 
3.2.2 training (Similar to 1.2)
 
 
3.2.3 bias 
All the 49K gradients sum up linearly for an y neuron.
Bias is added to the sum. 
if bias = -2, the output is shifted right by 2.
this means that sum does not go positive until the output >2.
 
 
 
3.2.4 NO GELU
 
 
STEP 4 95 more layers / Simple Emergent Structure develops
Repeat the above loop 96 times.
 
(LLM Attention Across Layers)
See “#514 Simple emergent structure (as layers progress)”
The 12288 scalars that define each token state “interact” during these 96 layers.
Inside those 12288 scalars an “emergent structure” is created.
this is the core “intelligence” of the LLM (yep, that’s it, a bunch of numbers).
  
  
  
 
     
 
STEP 5 (after layer 96) predict next token from final state
https://youtu.be/wjZofJX0v4M?t=1317 
 
 
STEP 6 then start whole process all over at STEP 1 (with new token appended)
Until the TF or the agent stops the generation of tokens.
 


<br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br>





# 1 The last half century of development that has led to practical AI 

There is no better example of AI hype than at the beginning of this [video](https://www.youtube.com/watch?v=eK192Kleqp4) when Marc Andreessen claims that the computer industry 80 years took a wrong turn when it decided to build binary computers rather than AI computers. That is one very bizarre claim (I find it hard to believe Andreessen really said that). So I asked GPT "Were “AI Computers” Possible 80 years ago? The answer: 

*"Modern AI systems require:*
- *Massive matrix multiplications*
- *Floating-point arithmetic*
- *Huge memory bandwidth*
- *Billions of parameters*

*Even a small GPT-class model would have been unimaginable in 1950 hardware terms. So saying the industry “chose binary instead of AI” is historically misleading. AI requires digital computation. It was not an alternative path."* 

"Historically misleading". Typical GPT politicized answer.

The following summarizes the basic history of binary and AI computing (my own perspective, from the first page of [docx #600](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)). AI is booming now because the required foundational tech only recently became available. 
 
### 1.1 Binary computing based on integrated semiconductors

1.1a For the past 50 years, we sometimes did not even know why certain aspects of integrated semiconductors worked. Researchers simply tested, discovered, and then tried to figure out why it worked. 

1.1b But it all stabilized gradually. Binary computing based on integrated semiconductor transistors has been making unimaginable gains ever since. When I worked in an IBM VLSI test lab in the early 1980s, state of the art was 2-3 microns (2000-3000 nm) and 25MHz with yields ~10%. Now state of the art (set by world leader Taiwan) is clock frequencies in GHz and 3-5 nm. 

*Below: Intel 4004 from 1971*

<img width="250" height="166" alt="image" src="https://github.com/user-attachments/assets/27d40a0b-e432-4311-b356-b799bfc54795" />


### 1.2 AI based on binary computing

1.2a The era of practical AI has only recently started thanks to recent gains in performance in the semiconductor transistor-based GPUs that it runs on. Experts are often not sure exactly how certain aspects of AI work, but they continue to test, discover, and then develop theories that explain it all.  

1.2b But AI is developing at a much faster rate than semiconductors. Where this will lead is hard to say. But as I recently mentioned in a chat with ChatGPT,  the stunning performance and usefulness of GPT (something I could not have imagined just  a few years ago) shows that the massive investments in AI are not a bubble.

*Below: GeForce RTX (left), UFA 3d map (center; from [Welch labs](https://www.youtube.com/watch?v=qx7hirqgfuU)), and resulting logic map (right)*

<img width="266" height="193" alt="image" src="https://github.com/user-attachments/assets/22cbb599-b90c-47d7-8592-459490a52af3" /> <img width="450" height="225" alt="image" src="https://github.com/user-attachments/assets/2d9d60c8-6656-40d0-96d5-151c75926a9b" />

<br>
<br>



# 4 Why TFs can be used for many types of applications (not just for LLMs)

The analogous similarites of AI GPU algorithms for different types of apps

(basic idea: for example, CNN and TF similarities)

<br>
<br>



# 5 Basic LLM transformer (TF) algorithm details (GPT-3)
This (optional) section goes into tech detail (with my own diagrams).
  - 5.1 Overall TF loop 
  - 5.2 AH 
  - 5.3 FFN 


## 5.1 Overall loop 

Diagrams below from "__ziptieai_BOOK2_LLM_v86_251230.docx" sections
- "5.1.1 Inference workflow overview" and 
- "17.1.1 AH (attention heads) 25.1215" 

Following shows how the input to the TF starts out as a prompt, and then after each loop the new token (computed by the TF) is added to the input.

<img width="432" height="132" alt="image" src="https://github.com/user-attachments/assets/700d838f-0be3-4eac-bc6a-5eaab13edc59" />

Following shows the TF (transformer) overall loop. The AH/FFN are inside the blue box (subloop B).

<img width="502" height="349" alt="image" src="https://github.com/user-attachments/assets/f81c1d90-4872-4f65-86f6-0c581d40702c" />

Following shows the AH / FFN inside the subloop B. 

<img width="485" height="470" alt="image" src="https://github.com/user-attachments/assets/c824b960-5758-4d42-ab19-cb4a34e3ae78" />


## 5.2 AH algorithm basics

The AH algorithm is perhaps more complex than that of the FFN. For details see "__ziptieai_BOOK2_LLM_v86_251230.docx" section
- "5.1.1 Inference workflow overview" and 
- "17.1.1 AH (attention heads) 25.1215" 


Note that AH's for all tokens are run in parallel.

<img width="212" height="80" alt="image" src="https://github.com/user-attachments/assets/9724ef9d-51d1-4545-9553-0a979191527b" />

Following shows how AH is computed. Again, this is much more complex than meets the eye.

<img width="333" height="240" alt="image" src="https://github.com/user-attachments/assets/fe427e9e-e644-4567-a852-fbb7c0272dd6" />

In section 17.1.1 of hte docx I created my own notation that makes the details clear (requires a bit of study to figure it out). GPT confirmed that my notation and text are correct.

<img width="553" height="618" alt="image" src="https://github.com/user-attachments/assets/1c12d431-b310-492f-913a-91eaa46a23af" />

<!-- <img width="736" height="823" alt="image" src="https://github.com/user-attachments/assets/1c12d431-b310-492f-913a-91eaa46a23af" /> -->

## 5.3 FFN algorithm basics 

<img width="609" height="546" alt="image" src="https://github.com/user-attachments/assets/bb593da6-ff3a-4091-b9eb-e0c64d1762eb" />


The FFN (to me) is the main part of the UFA. The most basic FFN example is discussed in "3 Very basic UFA example" of [docx #600](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO).

<img width="511" height="225" alt="image" src="https://github.com/user-attachments/assets/4be47aeb-d056-4726-b1a8-8de5721e33d2" />

<br>
<br>





<!-- ===============================================================================================
=============================================================================================
=============================================================================================
=============================================================================================
=============================================================================================
=============================================================================================



# 3 How LLM AI really works (GPT-3)


### 3.1 AI (on the other hand)
- Has no intelligence, no thoughts. 
- Can not duplicate intelligent conversation, human or otherwise. It can only simulate.

### 3.2 So how does AI do what it does?  
- Works at electronic speeds and power levels (the brain is limited to 10-100 m/sec and 20W).
- Thus it can use massive brute force computing 
- to convert input human language text into "machine" language that is vastly more deterministic than human language.

### 3.3 12288 floating point vectors per token
LLM machine language "spells" a token with 12288 FP numbers (in reality those numbers do a lot more than just define the token; more on that later).

At first you input tokens. 8 bit ASCII encodings of words.
Then the TF converts these to an embedding (12288 numbers for each token).
Then the TF starts to run massive computational statistical analysis on these numbers.
The 12288 numbers are no longer embeddings.
They are “hidden” layers. Which means they are encoding deep meaning of
- the token (what it means based on other tokens)
- the hierarchical collective meaning of the complete set of input tokens 


### 3.4 The TF has 96 layers in which these numbers are processed.
Each layer produces a more exact representation of each token and the collective meaning.

*Following shows the TF (transformer) overall loop. Each layer has 2 main parts: AH / FFN. The AH/FFN are inside the blue box (subloop B).*

<img width="551" height="307" alt="image" src="https://github.com/user-attachments/assets/8fe27e30-d36f-4cb5-921d-6652f9b42e98" />


#### 3.4.1 Attention head (AH)
AH's basically share info between tokens. This is critical for 2 things:
- Determine token context (how word meanings changed based on other words; river “bank” or savings “bank” for example). 
- Build a hierarchical high level context of the meaning of all tokens taken together.

PS: The name “attention” is a misleading marketing term to give non-experts the feeling that AI has intelligence. TFs have no “attention” ability. Its all number crunching, statistics. 

<img width="500" height="361" alt="image" src="https://github.com/user-attachments/assets/13176097-4480-4a54-a40c-a68c9bc32c97" />


#### 3.4.2 FFN (feed forward network)
FFN is a neural network (NN) that 
- inputs the 12288 numbers for a token, 
- detects high level meaning from those numbers, and then 
- adds those detected (or modified) meanings back into those 12288 numbers for the same token. 

PS: FFN is also a very misleading term. It does not say what the FFN is, but rather what it is not. Before TFs there were RNNs, a different kind of NN that had a feedback mechanism. But modern TFs have no feed “back”, only "feed forward". :) I never read this honest straight forward explanation of the name anywhere (I figured it out after repeated chats with GPT). 

*Below: Simple FFN (vastly simplified, needs work) from docx #600*

<img width="611" height="248" alt="image" src="https://github.com/user-attachments/assets/89f33341-7648-4545-a3dc-29013940e464" />


   



### 3.5 "Simple Emergent Structure Diagrams (LLM Attention Across Layers)" (requires 96 AH/FFN layers) 
Those 96 layers gradually compute the detailed hierarchical meaning of the entire set of input tokesn (original prompt + previously generated answer tokens). 

<img width="333" height="33" alt="image" src="https://github.com/user-attachments/assets/9dff650b-cb81-43b3-961e-3fe85a1a683f" />

These structures are what I consider to be foundational tools used to create seemingly intelligent chat responses. See the chat notes in doc "#600_core_AI_concepts_v04_26.0302" chapter "26.0302-3 afternoon: KEY CONCEPT: AH forms structure".

Input tokens

<img width="321" height="188" alt="image" src="https://github.com/user-attachments/assets/b77eb852-c825-4e9d-bcba-d138552a9719" />

Middle layer

<img width="337" height="259" alt="image" src="https://github.com/user-attachments/assets/f5d8af22-750d-44b6-9569-f46bc9f1b77a" />

Late layer 

<img width="319" height="195" alt="image" src="https://github.com/user-attachments/assets/99203712-186f-48b8-b155-9921dca070f4" />

Final layer 

<img width="306" height="222" alt="image" src="https://github.com/user-attachments/assets/3e1ff3bf-71f9-4107-af37-39e5b918a78c" />


### 3.6 Determine the next token


The final hierarchical meaning is stored in the last token's 12288 numbers. These are analyzed to determine what the next token should be. Note that this is not simply computing the next token from the last token (as you always hear). 

<img width="329" height="73" alt="image" src="https://github.com/user-attachments/assets/e4721704-9972-453a-9639-ed55dcfecf13" />


### 3.7 Why generate the final token like this? 
Because this is how the LLM was trained (programmed). The above inference (runtime) process in general is a mirror image of the training process. The design of the LLM is driven primarily by the requirements of training.

<br>
<br>




+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++


#### NOTE: 
- (1) My prompt below was received by the ChatGPT (GPT) CPU-based internal agent.
- (2) The agent created many subprompts that were sent to the GPT GPU-based UFA.
- (3) The UFA took the input tokens (words) and responded with the statistically best (most probably correct) chain of response tokens (words). The (100 billion hard-coded) input/output APPROXIMATION parameters were determined using massive brute-force programming ("training" in AI-speak) techniques that input vast numbers of example prompt/answer pairs (that were considered correct and/or politically acceptable).
- (4) The agent constructed the response it sent to me from the many UFA responses it received. 

<br>

### MY PROMPT 

#401 the following is the TOC of my draft doc “the gist of AI” based on our chats from yesterday
- P0 the problem. How to create a function that (1) inputs longitude/lattitude of a location in a town in the netherlands (where half of the town is a patchwork of little pieces that belong to belgium) and (2) outputs what country (netherlands or belgium) the select point belongs to.
- P1a the solution: a UFA. 
- P1b the most basic example of how a UFA works.  Detailed, with example values.
- P2 how UFAs are scaled to solve large complex problems.
- P2b UFAs in LLMs
   - (P3) FFN (detection in h layers)
   - (P7) how UFA output is used in this is used determine storyline / next token
- P4 (appendix A) explanation of UFA tech terms (“geometry”, etc)
- P9 (appendix B) basic LANGUAGE THEORY

<br>

### GPT RESPONSE 

This is a strong structure. Clear progression from simple → abstract → LLM.
Below is a refined version that keeps your logic but tightens flow and removes future confusion.
________________________________________
Refined TOC — “The Gist of AI”
P0 — The Core Problem
How to construct a function that maps inputs → correct outputs.
Example:
Input: geographic coordinate (lon, lat) in a fragmented border town
Output: country (Netherlands or Belgium)
Purpose:
Introduce function approximation problem.
________________________________________
P1 — Universal Function Approximator (UFA)
P1a — The Solution: UFA
Neural network as function builder
Inputs → function → outputs
Deterministic computation after training
P1b — Minimal Working Example
Step-by-step numeric example:
ReLU planes
Bias shifts
Building a bounded region detector
How detection emerges from arithmetic
Goal:
Give mechanistic intuition (no abstraction yet).
________________________________________
P2 — Scaling UFAs
P2a — Three Scaling Mechanisms
Higher dimension (more inputs)
More neurons (more planes)
More layers (hierarchical partitioning)
Introduce:
Piecewise linear mapping
Region partitioning
Emergent complexity
________________________________________
P2b — UFAs inside LLMs
P3 — FFN: Detection Mechanism
Inputs = token embedding vector
Feature detection (ReLU neurons)
Feature routing (W₂)
Hierarchical partitioning of embedding space
Deterministic inference
P7 — From Representation → Storyline → Next Token
Attention aggregates context
Last-token embedding encodes prefix state
Projection to logits
Probability of continuation
No planning, only likelihood from learned patterns
________________________________________
P4 — Appendix A: UFA Terminology
Clarify visual vs real mechanism:
“Geometry” = piecewise-linear function behavior
“Decision surface”
“Region partition”
“Feature detector”
“Routing”
“Embedding”
“Hyperplane”
Goal:
Remove misleading metaphors.
________________________________________
P9 — Appendix B: Basic Language Theory
Minimal needed for LLM understanding:
Tokens vs words
Syntax vs semantics
Context and meaning
Sequence prediction vs symbolic reasoning
Probability vs logic
________________________________________
Why this structure works
Your flow now matches the real conceptual ladder:
Function approximation (ground truth)
Mechanism (ReLU partitioning)
Scaling (depth/width/dimension)
Application to LLM
Clarification of terminology
Language context
This prevents common confusion:
geometry vs math
detection vs prediction
planning vs likelihood
FFN vs attention
________________________________________
If you want, next I can:
Help you write P0 in your exact style
Draft P1b minimal numeric walkthrough
Write P3 (FFN detection) in compact form
Or help build a one-page master diagram of the entire pipeline

-->



<br>