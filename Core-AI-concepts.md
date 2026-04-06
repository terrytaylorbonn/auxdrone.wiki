26.0406 [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)

<br>

#### This page is a work in progress (WIP).

<br>

**LLMs are mostly black boxes. The recent Anthrophic leak revealed the reason for that.** 

This wiki page (WIP) summarizes my take on AI (based on GPT-3). *Below: 3d visualizations of inference algorithms. Beautiful. But I am still not sure how they (like many of the accepted technical narratives) are supposed to help someone understand how LLM AI really works.*  

<img width="100" height="111" alt="image" src="https://github.com/user-attachments/assets/4f87a8ae-d564-4638-b0af-46d7fe8dea62" /> <img width="280" height="111" alt="image" src="https://github.com/user-attachments/assets/bc74ff72-3b13-4bd9-9a05-3580616223c7" />

<br>

### TOC 

#### The minimum you need to understand: 

- **1 Human intelligence** is Something magical (that AI does not have). 
- **2 Machine (AI) intelligence** is merely Binary computation. Nothing more. No real intelligence. 0.   The strength of AI is electronic signal/switching speeds and virtually unlimited power/size (compared to biological platforms).
- **3 An LLM (GPT-3)** is programmed (not "trained") to output a text response to text input (and recently other media). The response is a statistical approximation based on text input used to program ("train") the LLM NN ("neural" network). An LLM has 2 main components: 
    - Transformer (TF) that generates output tokens based on input tokens (the NN).
    - Internal "agent". A deterministic (like Python) program loop that interfaces between the human user and the TF. 
- **4 LLM TF functional overview.** The FFN (that detects meanings) and the AH (that xxxx).  
- **5 LLM internal Agent (iAgent) main loop.**

#### Also good to understand (need to renumber):

- **4 The last half century of development that has led to practical AI**. Its only recently become possible to implement brute-force AI computing methods (this situation is similar to how PC-based video was not possible until required computing HW for 3D graphics was developed). The key developments were
  - 4.1 Binary computing based on integrated semiconductors
  - 4.2 AI based on binary computing
- **5 Why LLM transformers (TFs) can be used for many types of applications** (not just for LLMs). TFs can be used for any function that (1) is too complex to model with deterministic equations and (2) can be "trained" (programmed) using massive amounts of training data.
- **6 Training (GPT-3)**. "training" uses complex SW tools and techniques to program TF weights and biases. The training SW compares the input and output of massive amounts of training text to tweak TF weight/bias values.  This is perhaps the most important topic:
  - TF design is driven by trainability.
  - Training is hit or miss, trial and error. Its a art. It often fails, and must start from 0.
  - The trainers do not see weight and bias values. They do not control the exact values.
  - Researchers run tests to discover where model "intelligence" is actually implemented in the TF. 
- [Limitations and hype](https://github.com/terrytaylorbonn/auxdrone/wiki/Limitations-and-hype)

<br>
<br>



<!-- 111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111 -->

# 1 What is human intelligence?

A mystery that is hosted/incarnated in the human brain. The most fascinating thing in the universe. Something brilliant all-knowing AI gurus, those who will lead us to a more enlightened future, compare to crude brute-force clocked binary circuit algorithms.

Human communication is pure magic:
- Input = hearing or reading words. Humans can hear and see. AI just has no senses. None.
- Language (written, spoken) = a very primitive inexact method of communicating the vastly complex thoughts, concepts, and ideas of humans.
- Each language has different structures for distilling / encoding meaning into written/audio form (I speak 4 languages, I know this from personal experience).
- You read words, you formulate thoughts, and you distill your response into language-specific text/words. Your thoughts are the driving force. AI (LLM TFs) just compute the next token.

Intelligence is the ability to understand things, imagine things, see relationships. Its what makes us human. AI has none of these things. None. AI's only value is as a tool for intelligent humans. And in that role AI is revolutionary.

Human intel is bound to time. Its like music.. a snapshot in time means nothing. 

<br>
<br>




<!-- 222222222222222222222222222222222222222222222222222222222222222222222222222222222222222 -->

# 2 What is machine (AI) intelligence?

*Diagram: The very term "artificial (man-made) intelligence" is a marketing gimmick*

<img width="125" height="100" alt="image" src="https://github.com/user-attachments/assets/56b0b452-d302-4c57-a25c-d38adabd359d" /> <br>

AI "intel" is clocked binary computation. A clock pulse causes circuits to compute outputs from inputs.
after enough time has passed for the output signals to reach the inputs of other circuits, the next clock pulse is generated. and so on. AI intel is simply a state machine. time itself means nothing. you can take a snapshot that reveals the entire state of the machine and its "intel".

**AI as a man-machine interface.** previous attempts were putting the machine in the human brain. that failed mostly (noteable were attempt to read magnetic fields to determine what the human was thinking... the brain is not electromagnetic, electrochemical, not mechanical). Current AI is a succesfull MMI. the interface? words, audio, video, imagery.

GPT: Why current AI succeeded. Not because we solved “thinking”. But because we used: language = already-encoded human thought. 

<br>
<br>




<!-- 3333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333 -->

# 3 What is an LLM (GPT-3)

### studying GPT-3 is worthwhile because the core aspects are still same for newest models.

An LLM is programmed (not "trained") to output a text response to text input (and recently other media). The response is a statistical approximation based on text input used to program ("train") the LLM NN ("neural" network). An LLM has 2 main components:
    - Transformer (TF) that generates output tokens based on input tokens (the NN).
    - Internal "agent". A deterministic (like Python) program loop that interfaces between the human user and the TF.

from BOOK 2 18.2 Overall workflow

<img width="380" height="466" alt="image" src="https://github.com/user-attachments/assets/cd48ca7e-f753-4bd9-bbe6-a17ffbff57a2" />

<br><br>






<!-- 444444444444444444444444444444444444444444444444444444444444444444444444444444444444444444444444444444 -->

# 3a The 2 main transformer (TF) components (FFN / AH)

GPT-3 LLM consists of
- transformer (TF) (the token sequence generator NN)
- an "internal agent", the code that interfaces between the human user and the TF. 


This section describes the 2 main components of the TF
- FFN (red box below)
- AH (orange box)

The diagram below shows (GPT-3) the FFN/AH for1 of 2048 tokens and 1 of 96 layers.

DIAGRAM 3a
 
<img width="430" height="268" alt="image" src="https://github.com/user-attachments/assets/4f979bad-9894-4c4f-a023-b298362489b0" />



 
## 3a.1 FFN 

The FFN detects meanings or patterns in the 12288 dimensions for each token. This section discusses
- 1 Neurons and interconnections
- 2 Detectors
 
### 1 Neurons and interconnections 

#### 1.1 overview for a single token

- 1) Each of 12288 token hidden layer dimensions (floating point numbers x1...x12288) are input to each of 49152 h layer detector neurons (h1... h49152).
- 2) Each 49152 detector neuron outputs (h1... h49152) is input to each of 12288 y layer output neurons (y1...y12288).

DIAGRAM 
 
<img width="247" height="200" alt="image" src="https://github.com/user-attachments/assets/d85bc5c9-8c55-4f78-929d-3d4142370d64" />


#### 1.2 h neurons

The h neurons perform detection (detection is explained later).

For each h layer neuron
- multiply x1 * W(x1) (weight)
- repeat for x2...x12288
- add all 12288 results
- add bias
- run GELU and output as result

<img width="311" height="217" alt="image" src="https://github.com/user-attachments/assets/7da92cab-c4ec-400b-a824-a7532c6033d6" />

  

#### 1.3 y neurons

The detections are merged back into the 12288 dims in the y layer.

For each y layer neuron
- multiply h1 * W(h1) (weight)
- repeat for h2...h49152
- add all 49152 results
- add bias
- run GELU (??) and output as final result 

<img width="245" height="249" alt="image" src="https://github.com/user-attachments/assets/1fc85e81-320b-4c9d-bc49-d8d21d4f5546" />

  
### 2 Detector (example)

A hidden layer turns a problem that cannot be solved by adding inputs into one that can — by first building detectors.

This section describes detector with an example.  **Many of the concepts and diagrams in this section are my original.**

#### 2.1 boolean XOR 

An XOR is used to detect when only 1 of 2 inputs is 1. This is a good example for FFN dectors which are often used to detect such an relationship between 2 dims for a token. 

diagram 2.1: boolean xor gate

<img width="264" height="66" alt="image" src="https://github.com/user-attachments/assets/1c6cb915-d7e9-4664-ac6b-e4d8c20f87f2" />
 

The following table shows example values <br>
x1    x2    y <br> 
0     0     0 <br>
0     1     1 <br>
1     0     1 <br>
1     1     0 <br>
 
#### 2.2 boolean XOR using "simple" gates

The reason for doing it this way is that to implement an XOR in the FFN we dont have the AI gate equivalents of an XOR.  We need to use "simple" gates (I am not sure what else to call them).

diagram 2.2: boolean xor using simple gates
  
<img width="374" height="126" alt="image" src="https://github.com/user-attachments/assets/97c6ae12-da64-4625-8543-49d473ae8e4b" />


The following table shows example values <br>
x1  x2  h1  h2  y <br>
0   0   0   1   0 <br>
0   1   0   0   1 <br>
1   0   0   0   1 <br>
1   1   1   0   0 <br>
 
#### 2.3 ai neuron xor using additive gates

The h and y neurons will serve as our "additive" gates. That means that you have 12K or 49K inputs, each of which is multiplied by a weight and **added** to the internal sum. Add the bias ot the sum, then do GELU and output.

diagram 2.3a: neuron xor
 
<img width="478" height="165" alt="image" src="https://github.com/user-attachments/assets/e54bbd50-db6c-477b-b2fe-b9854e3a60da" />


We want an XOR FFN
using neurons that 
  - add the weighted inputs 
  - add bias to the sum
  - (h only) output non-linear (detection only) outputs (0 or 1, not -1)

h1 (Hidden layer neuron): <br>
input x1 with W(h1.x1) = 1 <br>
input x2 with W(h1.x2) = 1 <br>
bias = -1 <br> 
GELU <br>
h1 = x1 AND x2 <br>

h2: <br>
input x1 with W(h2.x1) = -1 <br>
input x2 with W(h2.x2) = -1 <br>
bias = +1 <br>
GELU <br>
h2 = x1 NOR x2 <br>

y (output layer neuron): <br>
input h1 with W(y.h1) = -1 <br>
input h2 with W(y.h2) = -1 <br>
bias = +0.5 <br>
GELU (?)<br>
y = h1 NOR h2 <br>

result: <br>
y = x1 XOR x2 <br>
 
diagram 2.3b: h1, h2 as f ( x1, x2)

<img width="294" height="176" alt="image" src="https://github.com/user-attachments/assets/4c63df9d-4e52-42fd-8c69-b33ebea4cf2a" />
 

diagram 2.3c: y1 as f (h1, h2)
 
<img width="285" height="173" alt="image" src="https://github.com/user-attachments/assets/18c25d11-f19c-4dd0-9e08-05ff9f33a176" />


What the diagrams above show is that our additive gates will perform the (rough) equivalent to an XOR gate. There is much more explanation to write here (TODO). 


<br>
<br>



## 3a.2 AH

AH is based on Wx + b computations with "activation" function Softmax (not GELU).

This drawing summarizes all the computations in __ziptieai_BOOK2_LLM_v86_251230 section 17.1.1 "AH (attention heads)". Quite complex.

<img width="551" height="350" alt="image" src="https://github.com/user-attachments/assets/62345d1e-8dc3-44b4-82c2-d6019b62e964" />

### AH logic gates

- Below: The upper example shows 2 matrices multiplied. A 1x128 W matrix on left and 128x1 hidden layer on right produces 1x1 scaler (like FFN transistors: many inputs, one output).
- Below: The lower half shows a W maxtrix 128 x 12288 dot 12288 x 1 (all hidden layer vectors). Very typical for AH, many inputs, many outputs (AH is more modification and sharing of info, not FFN style detection). This is the equivalent of 128 transistors. 

<img width="235" height="309" alt="image" src="https://github.com/user-attachments/assets/6fa3c20c-2ea9-422c-bbec-1aa254ff2d1d" />

### AH detectors (QK + Softmax)

Softmax ref: https://towardsdatascience.com/understanding-sigmoid-logistic-softmax-functions-and-cross-entropy-loss-log-loss-dbbbe0a17efb/



- QK determines how much one token (128 dims) influences another token (the 128 dim V matrix is added to target token).  
- Softmax (SM) zeroes out the influence of all but 1-3 strongly related tokens (similar to how GELU zeroes out the influence of negative sums).




<br><br>


<!-- 333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333333 -->


# 3b The TF main loop (GPT-3)

This section describes the AH, FFN h layer, and FFN y output layer (inference only; for training see section 6). 

See also ["__ziptieai_BOOK2_LLM_.docx"](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) for 
- Ch1 "LLM basics" 
- Sections "5.1.1 Inference workflow overview" and "17.1.1 AH (attention heads)" (for more diagrams)



TOC
- 2.0 Overview diagram
- STEP 2.1 initial embedding
- STEP 2.2 AH
- STEP 2.3 FFN (overview)
- STEP 2.4 95 more layers / Simple Emergent Structure develops
- STEP 2.5 (after layer 96) predict next token from final state
- STEP 2.6 then start whole process all over at STEP 1 (with new token appended)



## 2.0 Overview diagram


Following shows how the input to the TF starts out as a prompt, and then after each loop the new token (computed by the TF) is added to the input.

<img width="432" height="132" alt="image" src="https://github.com/user-attachments/assets/700d838f-0be3-4eac-bc6a-5eaab13edc59" />


All steps. 

<img width="535" height="79" alt="image" src="https://github.com/user-attachments/assets/ee901582-7acb-4c78-9298-db022bd09c00" />
 
Steps diagram.

<img width="555" height="325" alt="image" src="https://github.com/user-attachments/assets/6b5e8707-50e3-49c1-bea3-2be3844cbf90" />

For simplicity, I use example diagrams with 3 tokens as input.

<img width="295" height="180" alt="image" src="https://github.com/user-attachments/assets/a5a973c9-d1a4-4aa0-9afc-c5451be8b1ad" />
 
 
## STEP 2.1 initial embedding

Input 3 tokens (3 sets of about 1-6 ASCII numbers). These are converted to 12288 FP numbers per token (embedding).
 
<img width="96" height="81" alt="image" src="https://github.com/user-attachments/assets/a6dc476c-7e82-491f-a6ff-0cef985a65b7" /> <img width="355" height="65" alt="image" src="https://github.com/user-attachments/assets/1cb47f72-10f7-4d77-80e7-5fde1cb6ac7d" />

Each token has 12288 scalars that define everything about the token.

<img width="237" height="172" alt="image" src="https://github.com/user-attachments/assets/3f74b2a8-ba97-4c38-bce7-b561301bf909" />

The initial embedding is then input to the 96 layer loop. When input, it is converted into whats called hidden state (still 12288 numbers), in the "hidden layer".
       
 
## STEP 2.2 AH NEW (insider hidden layers)

The algorithm is quite complex. 

AHs share info between related tokens.

<img width="320" height="56" alt="image" src="https://github.com/user-attachments/assets/73302212-c0ec-444d-9870-39cdd34c4c93" />
 
<img width="240" height="180" alt="image" src="https://github.com/user-attachments/assets/610f8686-c20f-475a-838b-fee1443555f7" />

The handwritten diagram below shows what is happening in the second diagram below.

<img width="329" height="196" alt="image" src="https://github.com/user-attachments/assets/58a7bce3-1860-4731-8dda-fcf200d9d18b" />

<img width="333" height="240" alt="image" src="https://github.com/user-attachments/assets/fe427e9e-e644-4567-a852-fbb7c0272dd6" />


<!-- ------------------------------------------------------
## xxx STEP 2 AH OLDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDD
The algorithm is quite complex. Following shows how AH is computed. 
<img width="333" height="240" alt="image" src="https://github.com/user-attachments/assets/fe427e9e-e644-4567-a852-fbb7c0272dd6" />
------------------------------------------------------- --> 

["_ziptieai_BOOK2_LLM.docx"](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) section 17.1.1 shows the notation I created that makes the details clear (GPT confirmed that my notation and text are correct).

<img width="553" height="618" alt="image" src="https://github.com/user-attachments/assets/1c12d431-b310-492f-913a-91eaa46a23af" />

In reality in GPT-3 there (I believe about 500 million AH connections for 2048 tokens (max size).

<img width="579" height="241" alt="image" src="https://github.com/user-attachments/assets/dd599b70-dc15-49eb-9f5d-6c84fb6d04b1" />

       
 
## STEP 2.3 FFN (overview) NEW
 
NOTE: The FFN (to me) is the main part of the UFA. "3.2.2 detectors" of this wiki page shows a simple 2 x, 4 h, and 1 y FFN. 

A basic FFN example is discussed in "3 Very basic UFA example" of [docx #600](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO).

<img width="511" height="225" alt="image" src="https://github.com/user-attachments/assets/4be47aeb-d056-4726-b1a8-8de5721e33d2" />

In reality, in GPT-3 there are 
- x1… x12288 inputs to each h layer. 
- 49152 (12288x4) total h layers (h1… h49152). 
- y outputs y1..y12288. 

A super massive computational surface.


<img width="575" height="423" alt="image" src="https://github.com/user-attachments/assets/bc722252-9cec-4d8d-afe2-e97fd2aee688" />

<!-- -----------------------------------------------------------------------------------------
## STEP 3 FFN (overview) OLDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDD
 
<img width="300" height="55" alt="image" src="https://github.com/user-attachments/assets/811fb455-a733-4de8-980a-16a259375930" />

<img width="191" height="150" alt="image" src="https://github.com/user-attachments/assets/f29b232c-3155-4f82-87f7-f9b24d0fdafa" />


Below shows 
- x1 and x2 (12288) are input to the FFN. 
- 2 hidden layer neurons (h1, h2).  
- y1 (12288) is the output. 



<img width="738" height="189" alt="image" src="https://github.com/user-attachments/assets/38654c9a-ec72-49d4-b413-85cd06aa4cea" /> 
------------------------------------------------------ -->
     
<!-- Below shows how 
- x1 (12288 scalars) is input to NN.
- y1 (12288 scalars) is the output.
In reality, there are 
- x1… x12288 inputs to each h layer.
- ~49K (12288x4) total h layers (h1… h49152)
- y1..y12288

this creates a massive computational, encoding region. 

<img width="380" height="144" alt="image" src="https://github.com/user-attachments/assets/39a47028-ea56-4ee7-99aa-ac59ca71fdfe" />
-->




## STEP 2.4 95 more layers / Simple Emergent Structure develops

- Repeat the above loop 95 times. 
- The 12288 scalars that define each token state “interact” during these 96 layers.
- Inside those 12288 scalars an “emergent structure” is created.

### this is the core “intelligence” of the LLM (yep, that’s it, a bunch of numbers).
See “#514 Simple emergent structure (as layers progress)”.

<img width="560" height="211" alt="image" src="https://github.com/user-attachments/assets/9ad914d5-4290-482f-a01f-41e7e9c958e1" />


During these 96 loops, 
(LLM Attention Across Layers)

  
First (the 12288 means the 12288 number for each token are being (1) AH shared and (2) FFN detected within a token. 
 
<img width="440" height="200" alt="image" src="https://github.com/user-attachments/assets/d86a6e10-f40e-42c2-b81e-1f758be0d01c" />

Middle

<img width="424" height="240" alt="image" src="https://github.com/user-attachments/assets/e02c9bcd-74ef-4efc-887f-135a45647598" />

Late

<img width="415" height="210" alt="image" src="https://github.com/user-attachments/assets/655bff02-d6d5-42ce-8e80-283329dea700" />

Final

<img width="135" height="85" alt="image" src="https://github.com/user-attachments/assets/8b9bd57e-6dba-4ce6-b991-5385671932f4" />

<img width="450" height="245" alt="image" src="https://github.com/user-attachments/assets/0a41476d-a7af-4e67-91ac-eff7c1530b42" />

     
 
## STEP 2.5 (after layer 96) predict next token from final state
https://youtu.be/wjZofJX0v4M?t=1317 
 
<img width="600" height="305" alt="image" src="https://github.com/user-attachments/assets/25a3da19-9f85-4941-a974-c3056b016949" />

 
## STEP 2.6 Then start whole process all over at STEP 2.1 (with new token appended)
Until the TF or the agent stops the generation of tokens.
 
<img width="600" height="137" alt="image" src="https://github.com/user-attachments/assets/e21ac1f3-8dc0-4db8-a42c-f13cbdb0a2a2" />


<br><br>


# 3c How the iAgent really works.


<br><br>



# 4 The last half century of development that has led to practical AI 

There is no better example of AI hype than at the beginning of this [video](https://www.youtube.com/watch?v=eK192Kleqp4) when Marc Andreessen claims that the computer industry 80 years took a wrong turn when it decided to build binary computers rather than AI computers. That is one very bizarre claim (I find it hard to believe Andreessen really said that). So I asked GPT "Were “AI Computers” Possible 80 years ago? The answer: 

*"Modern AI systems require:*
- *Massive matrix multiplications*
- *Floating-point arithmetic*
- *Huge memory bandwidth*
- *Billions of parameters*

*Even a small GPT-class model would have been unimaginable in 1950 hardware terms. So saying the industry “chose binary instead of AI” is historically misleading. AI requires digital computation. It was not an alternative path."*  "Historically misleading". Typical GPT politicized answer. AI is booming now because the required foundational tech only recently became available. Pretty basic stuff.

The following summarizes the basic history of binary and AI computing (my own perspective). See also
- ["\_\_ziptieai_BOOK2_LLM_.docx"](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) ch2 "How we got here"
- [docx #600](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)  


 
### 4.1 Binary computing based on integrated semiconductors

4.1a For the past 50 years, we sometimes did not even know why certain aspects of integrated semiconductors worked. Researchers simply tested, discovered, and then tried to figure out why it worked. 

4.1b But it all stabilized gradually. Binary computing based on integrated semiconductor transistors has been making unimaginable gains ever since. When I worked in an IBM VLSI test lab in the early 1980s, state of the art was 2-3 microns (2000-3000 nm) and 25MHz with yields ~10%. Now state of the art (set by world leader Taiwan) is clock frequencies in GHz and 3-5 nm. 

*Below: Intel 4004 from 1971*

<img width="250" height="166" alt="image" src="https://github.com/user-attachments/assets/27d40a0b-e432-4311-b356-b799bfc54795" />


### 4.2 AI based on binary computing

4.2a The era of practical AI has only recently started thanks to recent gains in performance in the semiconductor transistor-based GPUs that it runs on. Experts are often not sure exactly how certain aspects of AI work, but they continue to test, discover, and then develop theories that explain it all.  

4.2b But AI is developing at a much faster rate than semiconductors. Where this will lead is hard to say. But as I recently mentioned in a chat with ChatGPT,  the stunning performance and usefulness of GPT (something I could not have imagined just  a few years ago) shows that the massive investments in AI are not a bubble.

*Below: GeForce RTX (left), UFA 3d map (center; from [Welch labs](https://www.youtube.com/watch?v=qx7hirqgfuU)), and resulting logic map (right)*. The map is of a UFA that has 2 inputs (lat/longitude), and the output is binary (in Belgium or Netherlands).  

<img width="500" height="144" alt="image" src="https://github.com/user-attachments/assets/0c692014-e302-42fd-bc2c-5735b9048e2d" />


<!-- -------------------------------------------------------------------
<img width="266" height="193" alt="image" src="https://github.com/user-attachments/assets/22cbb599-b90c-47d7-8592-459490a52af3" /> <img width="450" height="225" alt="image" src="https://github.com/user-attachments/assets/2d9d60c8-6656-40d0-96d5-151c75926a9b" />
----------------------------------------------------------------------- -->

<br>
<br>



# 5 Why TFs can be used for many types of applications (not just for LLMs)

The analogous similarites of AI GPU algorithms for different types of apps (basic idea: for example, CNN and TF similarities).
For details see the following.


### Docx #600

<img width="558" height="241" alt="image" src="https://github.com/user-attachments/assets/241e2c68-4413-4ffb-9da3-d538d35ccc00" />

### ["_ziptieai_BOOK2_LLM.docx"](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) ch 16 LLM analogies 

<img width="570" height="205" alt="image" src="https://github.com/user-attachments/assets/cf7b3e77-3563-4d16-aae0-204d2105e27d" />


### ["_ziptieai_BOOK2_LLM.docx"](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) ch 15a Other UFA 

<img width="630" height="410" alt="image" src="https://github.com/user-attachments/assets/95a99288-748a-48b2-baae-62ec597c4dd1" />


<br>
<br>



# 6 Training (GPT-3) details

(my own take). "training" uses training SW to program the TF (set the weights and biases). The training SW compares the input and output for massive amounts of text to compute the weights/bias values. The TF learns nothing. 

## AH softmax

https://www.geeksforgeeks.org/machine-learning/derivative-of-the-softmax-function-and-the-categorical-cross-entropy-loss/

I dont quite understand the math.. but basically the loss function is a very simple math function (best for easy computing).

<img width="275" height="249" alt="image" src="https://github.com/user-attachments/assets/c01f2646-0d10-42cc-9587-9907287f56ec" />



## FFN training

### About the 3d loss "hills and valleys" diagrams

The loss function should be a 2d f(x) = (loss equation). But you often see these 3d visualizations. Not really such what these are supposed to be. Changing a single Wx will change the loss curve to some extent for all other Wx's. But this diagram shows apparently 2 inputs and output on the z axis. I still have not figure out the meaning. 

https://youtu.be/qx7hirqgfuU?t=900 

<img width="373" height="174" alt="image" src="https://github.com/user-attachments/assets/4f9854b0-8ff8-4b8d-aac2-e9c1f7ba9e47" />


### h layer W
Assume W = 0.5 is the best fit. Then 
as W goes to + infinity the square(slope) gets bigger.. 
as W goes  to – infinity then the square(slope) gets bigger (but not quite as fast)
these are the gradients.

<img width="266" height="211" alt="image" src="https://github.com/user-attachments/assets/e3b8c060-a585-4edb-9a72-db8cb452deba" />

 
### h layer bias ??
All the 12288 gradients sum up linearly for an h neuron.
Bias is added to the sum. 
if bias = -2, the output I shifted right by 2.
this means that sum does not go positive until the output >2.
 
### h layer GELU ??

<img width="214" height="97" alt="image" src="https://github.com/user-attachments/assets/a4e4ede3-75f5-4f99-b0b9-404975daef42" />

### y (output) layer W

<img width="300" height="260" alt="image" src="https://github.com/user-attachments/assets/abd69704-3d1f-4a2c-9f56-85f5b397e3c0" />

### y (output) layer b (??)


### For details 

see ["_ziptieai_BOOK2_LLM.docx"](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) chapters
- 5.1.4 
- 19 LLM transformer training 

<img width="569" height="848" alt="image" src="https://github.com/user-attachments/assets/46691cae-6a38-4bb2-af7f-88f8d8bb6dbf" />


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



# 3a The 2 main transformer (TF) components (FFN/AH)

xxxxwas The core AI functional components 26.0404 (rewrite in progress....)


GPT: Researchers often describe neurons as:
- threshold units
- feature detectors
- basis functions

Attention + FFN together form something like:
- logic gates  +  wiring between tokens

Your analogy actually captures this well:
- FFN  ≈ logic gates
- AH   ≈ signal routing / wiring

That combination is what allows transformers to build complex reasoning structures over many layers.



### TOC 
- 2.1 FFN 
- 2.2 AH 

## 2.1 FFN detectors, logic gates 


#### h gates

x1 ... x12288 as inputs, each multiplied by its own weight W. Results added together, bias added to sum, then that result put through GELU.

<img width="311" height="217" alt="image" src="https://github.com/user-attachments/assets/7da92cab-c4ec-400b-a824-a7532c6033d6" />
 
#### y gates

h1 ... x49152 as inputs, each multiplied by its own weight W. Results added together, bias added to sum. This is final result (no GELU?).

<img width="245" height="249" alt="image" src="https://github.com/user-attachments/assets/1fc85e81-320b-4c9d-bc49-d8d21d4f5546" />
 
### FFN detectors  

Following diagram shows how to create a simple detector. For
- x1 h1
  - The Wx1 line with GELU. 
  - That line inverted (W < 0).
  - Add bias. For x1 < ~1 we get output.
- x1 h2 same, except W > 0. 
- x2 h3,h4 do the same but for x2

If input these all to y, then they only positie where they all add up >0. 

How to get away from the x origin? I think with 12288 x, and 49152 h, and 12288 y the actual outputs are not simple 2-planes like what I showed above. and they are not all around the origin. Need to check this with GPT.

<img width="560" height="560" alt="image" src="https://github.com/user-attachments/assets/eb235901-f37a-4765-9c32-ed9cf7560e6c" />

<br><br>

**3D VISUALIZATIONS OF INFERENCE ALGORITHMS ARE USELESS**

The detector demo described above shows that the resulting output value depends on the SUM of all h outputs. But the diagram below (left) is a typical 3D visualization of inference that attempts to show the output graphs of all h outputs (many W*x plots are superimposed on each other, making it impossible to recognize the the end result as a single surface (right)).  


<img width="450" height="225" alt="image" src="https://github.com/user-attachments/assets/2d9d60c8-6656-40d0-96d5-151c75926a9b" />

Another such diagram (https://youtu.be/qx7hirqgfuU?t=1681):

<img width="420" height="166" alt="image" src="https://github.com/user-attachments/assets/bc74ff72-3b13-4bd9-9a05-3580616223c7" />


### FFN logic gates (h and y combined: AI logic gates)

Example below uses sigma (not GELU). Shows how an XOR is created for a simple 2 input x, 2 hidden h, one y output. I included this diagram because it shows how logic gates are created. 
 
 
<img width="395" height="156" alt="image" src="https://github.com/user-attachments/assets/eb7ab577-f202-49af-b495-76e0337feb1e" />





-->


<!-- 
The Strange Math That Predicts (Almost) Anything
https://www.youtube.com/watch?v=KZeIEiBrT_w
*From [docx #600](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO):* <br> <img width="344" height="29" alt="image" src="https://github.com/user-attachments/assets/81a7739f-c586-488c-acb5-0ec1588e782e" /> <br> 
-->
<!-- Much of the content below has been taken from ["__ziptieai_BOOK2_LLM_.docx"](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) and [docx #600](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)*.
 -->




<!--
https://youtu.be/Ln8pV1AXAgQ?t=20 Visualization of the universal approximation theorem [Hugo Mougard](https://www.youtube.com/@hugomougard)

<img width="520" height="290" alt="image" src="https://github.com/user-attachments/assets/d5f7d263-c752-46a2-8636-5cd960f1f432" />

https://www.youtube.com/watch?v=Ijqkc7OLenI The Universal Approximation Theorem for neural networks [Michael Nielsen](https://www.youtube.com/@MichaelNielsen)
-->
<br>