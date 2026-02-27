26.0228 [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) [Git](https://github.com/terrytaylorbonn?tab=repositories)

<br>

I am working with ChatGPT to develop the concept of AI more as a new form of computing based on binary logic platforms (GPUs), and not as a source of man made "intelligence". I am still trying to reach a common consensus with GPT about the validity of my ideas.

TOC
- 1 The last half century of development that has led to practical AI
- 2 Reality check: The limitations of AI
- 3 The most basic UFA example (in ch3 of [docx #600](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO))

<br>

## 1 The last half century of development that has led to practical AI 

(from the first page of [docx #600](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO))




### 1) Binary computing based on integrated semiconductors

1a) For the past 50 years, we sometimes did not even know why certain aspects of integrated semiconductors worked. Researchers simply tested, discovered, and then tried to figure out why it worked. 

1b) But it all stabilized gradually. Binary computing based on integrated semiconductor transistors has been making unimaginable gains ever since. When I worked in an IBM VLSI test lab in the early 1980s, state of the art was 2-3 microns (2000-3000 nm) and 25MHz with yields ~10%. Now state of the art (set by world leader Taiwan) is clock frequencies in GHz and 3-5 nm. 

*Below: Intel 4004 from 1971*

<img width="250" height="166" alt="image" src="https://github.com/user-attachments/assets/27d40a0b-e432-4311-b356-b799bfc54795" />


### 2) AI based on binary computing

2a) The era of practical AI has only recently started thanks to recent gains in performance in the semiconductor transistor-based GPUs that it runs on. Experts are often not sure exactly how certain aspects of AI work, but they continue to test, discover, and then develop theories that explain it all.  

2b) But AI is developing at a much faster rate than semiconductors. Where this will lead is hard to say. But as I recently mentioned in a chat with ChatGPT,  the stunning performance and usefulness of GPT (something I could not have imagined just  a few years ago) shows that the massive investments in AI are not a bubble.

*Below: GeForce RTX (left), UFA 3d map (center; from [Welch labs](https://www.youtube.com/watch?v=qx7hirqgfuU)), and resulting logic map (right)*

<img width="266" height="193" alt="image" src="https://github.com/user-attachments/assets/22cbb599-b90c-47d7-8592-459490a52af3" /> <img width="450" height="225" alt="image" src="https://github.com/user-attachments/assets/2d9d60c8-6656-40d0-96d5-151c75926a9b" />


<br>
<br>

## 2 Reality check: The limitations of AI

AI hype started even before the semiconductor era. 70 years AI pioneers were confident AI would surpass human intelligence in just a few years. 40 years college classmates (engineering students) were making the same predictions. And so it is today. Below is my "spoiler alert" about the very significant (compared to real intelligence) limitations of the **revolutionary engineering marvel** that is man-made (artificial) "intelligence". 

- The comparison of AI "neurons" to animal brain neurons is only an analogy (I compare AI neurons to transistors).
- AI models are programmed (they do not learn).
- UFA (universal function **approximator**) produces results that are **approximations** based on statistical analysis. While this has its advantages, the drawbacks should be obvious.
- You will only understand AI if you understand the core of how it works (namely the UFA).
- Applications of AI based on misconceptions and hype are costly (and sometimes dangerous) to the end user (Elon Musk's much-hyped FSD is a prime example).

*Below: The UFA makes a bad approximation (marketing term:“hallucination”)*

<img width="252" height="198" alt="image" src="https://github.com/user-attachments/assets/b0ae67cf-8791-4135-b5ff-be6d4bbf95b7" />


<br><br>

## 3 The most basic UFA example (in ch3 of [docx #600](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO))

If you understand the absolute most basic UFA example in ch3 of [docx #600](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), then you understand the core building blocks of AI (what I call the "AI transistor" and "AI logic gates").

<img width="524" height="178" alt="image" src="https://github.com/user-attachments/assets/e64af540-e2eb-4d09-bedc-3c44eea74e99" />

<br>


<!-- ===============================================================================================
=============================================================================================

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