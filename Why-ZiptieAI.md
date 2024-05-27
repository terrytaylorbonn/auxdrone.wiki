<!--




sfadfsa


-->

In May 2024, I watched what was for me a very inspiring drone video: [Understanding OpenTX - What helped me the most](https://www.youtube.com/watch?v=w33syhcWsHM). During the first 3 minutes the author gives an honest summary of his (initially) very negative experience trying to configure OpenTX (the OS for the RC stick controller you use to control a drone). He talks about how he almost gave up on OpenTX. I was so happy to hear an honest assessment of OpenTX (EdgeTX) that I bought him a $5 coffee. "Honest"? Spend enough time watching Youtube videos from drone experts who get the latest gadgets from the drone manufacturers for free, and you'll start to understand what I mean. 

I myself started with EdgeTX, a follow-on to OpenTX. It took me 2 full days of frustation before I got my setup to magically work. For the details of what I did, open [4.3-1_TxRx_(SBEE)_tx12-rp1_v22_24.0401.docx](https://drive.google.com/drive/folders/1WlY6zvOpCwWWgh_mhLvZRCXwSPR9WZ7B), and start reading at "0a Overview" until "RP1 went solid green" (disclaimer: this was my first time configuring an RC, so my process was rather chaotic). There is also a [wiki page](https://github.com/terrytaylorbonn/auxdrone/wiki/4.3-Peripherals-config) that summarizes the docs on the Gdrive (this is a great example of how this wiki makes it easy to find tech docs). 

I initially tried to find answers in a [discussion group thread](https://discuss.ardupilot.org/t/am-i-correct-in-how-to-connect-elrs-receiver-to-the-pixhawk-6c/100577/16). Note the desperation of some of the participants and my comment at the end. Its hard to have anything but praise for the experts in the discussion group, because they are helping for free (the wonderful business model that is open source). I just wish they would stop telling me its easy and that I need to read some confusing and poorly maintained documentation.   

2 months after I got the RC working, I had finally spent enough time hacking around that I finally understood how it all worked. I summarized my understanding in [7a_tech_overview_#5_RC-RX-FC_v04_24.0525.docx](https://drive.google.com/drive/folders/1R1ARg4jw0iTMR_6UeNNsEmrSWqSzS_05) and on the [wiki page](https://github.com/terrytaylorbonn/auxdrone/wiki/7a-Tech-notes) (disclaimer: I am not 100% sure that all the details in my (rough draft) doc are correct).  

This is an example of why I created ZiptieAI (a work-in-progress). The goal is to help myself (and others) avoid the rabbit holes and spend more time creating great AI drone platforms.
