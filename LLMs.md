25.0519 (0515)


On this wiki [page](https://github.com/terrytaylorbonn/auxdrone/wiki/How-NOT-to-study-AI) I post comments about how you dont need to develop your own models. So, logically, in this section I talk about how to do just that :).


<br><br>




Overview of this section is to 
- 1 Simply connecting to LLMs (remote LLM)
- 2 Local LLM (HugFace)
- 3 Fined-tuned local
- 4 Building (very basic) LLMs from scratch (Karpathy)



Building LLMs
- [#386_()\_micrograd_KARPATHY_.docx](https://github.com/terrytaylorbonn?tab=repositories)
- [#387_()\_build_gpt_scratch_KARPATHY_.docx](https://github.com/terrytaylorbonn?tab=repositories)

Reference:
- [#498b_ai_deep_dive_KARPATHY_.docx](https://github.com/terrytaylorbonn?tab=repositories)

<br><br>



## My version of the Karpathy "deep dive" (P1-P4)


See [#498b_ai_deep_dive_KARPATHY_.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) for details (the docx is a very draft WIP).


Following diagram (some details may be wrong; still working on this) summarizes the  
- P1 Base model: The main token generator (takes input tokenized text and outputs single tokens)
- P2 LLM model: Patch or “wrapper” around P1 that enables easier communication.
- P3 Agent: Binary program (python) that drives script/human interaction.
- P4 External: Various resources at disposal of agent.
 
![image](https://github.com/user-attachments/assets/8ff5bf5a-c2df-400a-8165-bbd398957650)


<br>

## ChatGPT: The name says it all

![image](https://github.com/user-attachments/assets/a11af789-8a4b-44d5-988a-0ee9d130e7ba)

<br>







# 1 GPT: how to connect to model

<html>
<body>
<!--StartFragment--><article class="text-token-text-primary w-full" dir="auto" data-testid="conversation-turn-3" data-scroll-anchor="false"><div class="text-base my-auto mx-auto py-5 [--thread-content-margin:--spacing(4)] @[37rem]:[--thread-content-margin:--spacing(6)] @[72rem]:[--thread-content-margin:--spacing(16)] px-(--thread-content-margin)"><div class="[--thread-content-max-width:32rem] @[34rem]:[--thread-content-max-width:40rem] @[64rem]:[--thread-content-max-width:48rem] mx-auto flex max-w-(--thread-content-max-width) flex-1 text-base gap-4 md:gap-5 lg:gap-6 group/turn-messages focus-visible:outline-hidden" tabindex="-1"><div class="group/conversation-turn relative flex w-full min-w-0 flex-col"><div class="relative flex-col gap-1 md:gap-3"><div class="flex max-w-full flex-col grow"><div data-message-author-role="user" data-message-id="5ec159e6-c02a-414f-84ce-a6e7ccf71776" dir="auto" class="min-h-8 text-message relative flex w-full flex-col items-end gap-2 text-start break-words whitespace-normal [.text-message+&amp;]:mt-5"><div class="flex w-full flex-col gap-1 empty:hidden items-end rtl:items-start"><div class="relative max-w-[var(--user-chat-width,70%)] bg-token-message-surface rounded-3xl px-5 py-2.5"><div class="whitespace-pre-wrap">how do i connect an agent to a model that is a small experimental model i created?</div></div></div></div></div><div class="flex absolute start-0 end-0 flex justify-end"><div class="touch:-me-2 touch:-ms-3.5 -ms-2.5 -me-1 flex items-center p-1 select-none focus-within:transition-none hover:transition-none duration-300 group-hover/turn-messages:delay-300 pointer-events-none opacity-0 motion-safe:transition-opacity group-hover/turn-messages:pointer-events-auto group-hover/turn-messages:opacity-100 group-focus-within/turn-messages:pointer-events-auto group-focus-within/turn-messages:opacity-100 has-data-[state=open]:pointer-events-auto has-data-[state=open]:opacity-100"><span class="" data-state="closed"><button class="text-token-text-secondary hover:bg-token-main-surface-secondary rounded-lg" aria-label="Copy" data-testid="copy-turn-action-button"><span class="touch:w-[38px] flex h-[30px] w-[30px] items-center justify-center"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></span></button></span><span class="" data-state="closed"><button class="text-token-text-secondary hover:bg-token-main-surface-secondary rounded-lg" aria-label="Edit message"><span class="touch:w-[38px] flex h-[30px] w-[30px] items-center justify-center"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M13.2929 4.29291C15.0641 2.52167 17.9359 2.52167 19.7071 4.2929C21.4784 6.06414 21.4784 8.93588 19.7071 10.7071L18.7073 11.7069L11.6135 18.8007C10.8766 19.5376 9.92793 20.0258 8.89999 20.1971L4.16441 20.9864C3.84585 21.0395 3.52127 20.9355 3.29291 20.7071C3.06454 20.4788 2.96053 20.1542 3.01362 19.8356L3.80288 15.1C3.9742 14.0721 4.46243 13.1234 5.19932 12.3865L13.2929 4.29291ZM13 7.41422L6.61353 13.8007C6.1714 14.2428 5.87846 14.8121 5.77567 15.4288L5.21656 18.7835L8.57119 18.2244C9.18795 18.1216 9.75719 17.8286 10.1993 17.3865L16.5858 11L13 7.41422ZM18 9.5858L14.4142 6.00001L14.7071 5.70712C15.6973 4.71693 17.3027 4.71693 18.2929 5.70712C19.2831 6.69731 19.2831 8.30272 18.2929 9.29291L18 9.5858Z" fill="currentColor"></path></svg></span></button></span></div></div></div></div></div></div></article><article class="text-token-text-primary w-full" dir="auto" data-testid="conversation-turn-4" data-scroll-anchor="false"><h6 class="sr-only">ChatGPT said:</h6><div class="text-base my-auto mx-auto py-5 [--thread-content-margin:--spacing(4)] @[37rem]:[--thread-content-margin:--spacing(6)] @[72rem]:[--thread-content-margin:--spacing(16)] px-(--thread-content-margin)"><div class="[--thread-content-max-width:32rem] @[34rem]:[--thread-content-max-width:40rem] @[64rem]:[--thread-content-max-width:48rem] mx-auto flex max-w-(--thread-content-max-width) flex-1 text-base gap-4 md:gap-5 lg:gap-6 group/turn-messages focus-visible:outline-hidden" tabindex="-1"><div class="group/conversation-turn relative flex w-full min-w-0 flex-col agent-turn"><div class="relative flex-col gap-1 md:gap-3"><div class="flex max-w-full flex-col grow"><div data-message-author-role="assistant" data-message-id="e233e661-a0aa-4cf3-b2db-649c10124e22" dir="auto" class="min-h-8 text-message relative flex w-full flex-col items-end gap-2 text-start break-words whitespace-normal [.text-message+&amp;]:mt-5" data-message-model-slug="gpt-4o"><div class="flex w-full flex-col gap-1 empty:hidden first:pt-[3px]"><div class="markdown prose dark:prose-invert w-full break-words dark"><p data-start="0" data-end="240" class="">To connect an <strong data-start="14" data-end="23">agent</strong> to a <strong data-start="29" data-end="66">small experimental language model</strong> you've created, you'll need to establish an interface between the two. Here's a high-level breakdown of the steps, followed by more detailed options depending on your setup.</p>
<hr data-start="242" data-end="245" class="">
<h2 data-start="247" data-end="265" class="">🔧 Key Concepts</h2>
<ul data-start="267" data-end="578">
<li data-start="267" data-end="373" class="">
<p data-start="269" data-end="373" class=""><strong data-start="269" data-end="278">Agent</strong>: A system that sends prompts/queries and handles responses (e.g., a chatbot, script, or tool).</p>
</li>
<li data-start="374" data-end="479" class="">
<p data-start="376" data-end="479" class=""><strong data-start="376" data-end="385">Model</strong>: Your experimental language model, likely a trained model (e.g., a small transformer or RNN).</p>
</li>
<li data-start="480" data-end="578" class="">
<p data-start="482" data-end="578" class=""><strong data-start="482" data-end="495">Interface</strong>: The way the agent communicates with the model (API, function call, socket, etc.).</p>
</li>
</ul>
<hr data-start="580" data-end="583" class="">
<h2 data-start="585" data-end="628" class="">✅ Options to Connect an Agent to a Model</h2>
<h3 data-start="630" data-end="674" class="">1. <strong data-start="637" data-end="674">Function-based Interface (Python)</strong></h3>
<p data-start="675" data-end="725" class="">If your model is just a Python object or function:</p>
<pre class="overflow-visible!" data-start="727" data-end="1037"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">python</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-comment"># Define your model as a callable function</span></span><span>
</span><span><span class="hljs-keyword">def</span></span><span> </span><span><span class="hljs-title function_">my_model</span></span><span>(</span><span><span class="hljs-params">prompt</span></span><span>):
    </span><span><span class="hljs-comment"># Your generation logic here</span></span><span>
    </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-string">"This is a response to: "</span></span><span> + prompt

</span><span><span class="hljs-comment"># Your agent uses this function</span></span><span>
</span><span><span class="hljs-keyword">def</span></span><span> </span><span><span class="hljs-title function_">agent</span></span><span>():
    user_input = </span><span><span class="hljs-built_in">input</span></span><span>(</span><span><span class="hljs-string">"You: "</span></span><span>)
    response = my_model(user_input)
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"Agent:"</span></span><span>, response)

agent()
</span></span></code></div></div></pre>
<p data-start="1039" data-end="1098" class="">Use this if your model runs in the same Python environment.</p>
<hr data-start="1100" data-end="1103" class="">
<h3 data-start="1105" data-end="1133" class="">2. <strong data-start="1112" data-end="1133">Web API Interface</strong></h3>
<p data-start="1134" data-end="1215" class="">Wrap your model in a small web API using something like <strong data-start="1190" data-end="1201">FastAPI</strong> or <strong data-start="1205" data-end="1214">Flask</strong>:</p>
<pre class="overflow-visible!" data-start="1217" data-end="1588"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">python</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">from</span></span><span> fastapi </span><span><span class="hljs-keyword">import</span></span><span> FastAPI, Request
</span><span><span class="hljs-keyword">import</span></span><span> uvicorn

app = FastAPI()

</span><span><span class="hljs-meta">@app.post(<span class="hljs-params"><span class="hljs-string">"/generate"</span></span></span></span><span>)
</span><span><span class="hljs-keyword">async</span></span><span> </span><span><span class="hljs-keyword">def</span></span><span> </span><span><span class="hljs-title function_">generate</span></span><span>(</span><span><span class="hljs-params">request: Request</span></span><span>):
    data = </span><span><span class="hljs-keyword">await</span></span><span> request.json()
    prompt = data[</span><span><span class="hljs-string">"prompt"</span></span><span>]
    </span><span><span class="hljs-comment"># Call your model here</span></span><span>
    result = your_model(prompt)
    </span><span><span class="hljs-keyword">return</span></span><span> {</span><span><span class="hljs-string">"response"</span></span><span>: result}

</span><span><span class="hljs-keyword">if</span></span><span> __name__ == </span><span><span class="hljs-string">"__main__"</span></span><span>:
    uvicorn.run(app, host=</span><span><span class="hljs-string">"0.0.0.0"</span></span><span>, port=</span><span><span class="hljs-number">8000</span></span><span>)
</span></span></code></div></div></pre>
<p data-start="1590" data-end="1670" class="">Your agent can then send HTTP POST requests to <code data-start="1637" data-end="1669">http://localhost:8000/generate</code>.</p>
<hr data-start="1672" data-end="1675" class="">
<h3 data-start="1677" data-end="1724" class="">3. <strong data-start="1684" data-end="1724">Command-line / Process Communication</strong></h3>
<p data-start="1725" data-end="1834" class="">If your model runs in a separate process (e.g., it's a compiled binary or separate script), use <code data-start="1821" data-end="1833">subprocess</code>:</p>
<pre class="overflow-visible!" data-start="1836" data-end="2059"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">python</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">import</span></span><span> subprocess

</span><span><span class="hljs-keyword">def</span></span><span> </span><span><span class="hljs-title function_">call_model</span></span><span>(</span><span><span class="hljs-params">prompt</span></span><span>):
    result = subprocess.run([</span><span><span class="hljs-string">"python"</span></span><span>, </span><span><span class="hljs-string">"my_model.py"</span></span><span>], </span><span><span class="hljs-built_in">input</span></span><span>=prompt.encode(), capture_output=</span><span><span class="hljs-literal">True</span></span><span>)
    </span><span><span class="hljs-keyword">return</span></span><span> result.stdout.decode()

</span><span><span class="hljs-built_in">print</span></span><span>(call_model(</span><span><span class="hljs-string">"What is AI?"</span></span><span>))
</span></span></code></div></div></pre>
<hr data-start="2061" data-end="2064" class="">
<h3 data-start="2066" data-end="2103" class="">4. <strong data-start="2073" data-end="2103">Socket-based Communication</strong></h3>
<p data-start="2104" data-end="2226" class="">For more robust setups or real-time systems, use sockets (TCP/UDP). Useful when model and agent run on different machines.</p>
<hr data-start="2228" data-end="2231" class="">
<h2 data-start="2233" data-end="2272" class="">🔄 Bonus: Using LangChain or Autogen</h2>
<p data-start="2273" data-end="2395" class="">If you’re building agents with frameworks like <strong data-start="2320" data-end="2333">LangChain</strong>, you can register your model as a custom <code data-start="2375" data-end="2380">LLM</code> wrapper class.</p>
<pre class="overflow-visible!" data-start="2397" data-end="2591"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">python</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">from</span></span><span> langchain.llms.base </span><span><span class="hljs-keyword">import</span></span><span> LLM

</span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">MyCustomModel</span></span><span>(</span><span><span class="hljs-title class_ inherited__">LLM</span></span><span>):
    </span><span><span class="hljs-keyword">def</span></span><span> </span><span><span class="hljs-title function_">_call</span></span><span>(</span><span><span class="hljs-params">self, prompt, stop=<span class="hljs-literal">None</span></span></span><span>):
        </span><span><span class="hljs-keyword">return</span></span><span> your_model(prompt)

</span><span><span class="hljs-comment"># Then use it in LangChain tools or chains</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2593" data-end="2596" class="">
<h2 data-start="2598" data-end="2611" class="">📦 Summary</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Method | When to Use
-- | --
Function Call | Same process, simplest form
Web API (FastAPI) | Reusable or remote access
Subprocess | Model is external script or binary
Sockets | Custom setups, distributed agents
LangChain Wrapper | Using agent frameworks like LangChain

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="3061" data-end="3064" class="">
<p data-start="3066" data-end="3092" class="">If you tell me more about:</p>
<ul data-start="3093" data-end="3295">
<li data-start="3093" data-end="3174" class="">
<p data-start="3095" data-end="3174" class="">What framework or model you're using (PyTorch? Hugging Face? Something custom?)</p>
</li>
<li data-start="3175" data-end="3232" class="">
<p data-start="3177" data-end="3232" class="">What kind of agent you're building (chatbot? CLI? web?)</p>
</li>
<li data-start="3233" data-end="3295" class="">
<p data-start="3235" data-end="3295" class="">Whether you want to run it locally or expose it as a service</p>
</li>
</ul>
<p data-start="3297" data-end="3348" class="">…I can give a more tailored answer or code snippet.</p></div></div></div></div></div></div></div></div></article><!--EndFragment-->
</body>
</html>


# 2 Local LLM (HugFace)


# 3 Fined-tuned local


# 4 Building (very basic) LLMs from scratch (Karpathy)




