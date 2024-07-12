24.0712

I wrote on the previous wiki page ("[The race](The-race)") about the new drone dev paradigms, and how they made it possible to build drones in a kitchen workshop without human assistance. But its not easy. There are often quite a few (unexpected) obstacles to racing ahead with DIY intelligent drones. This wiki page describes the main obstacles and how ZiptieAI can help you deal with them.  

- 1 The missing big picture demo series
- 2 Open source software often means chaos
- 3 Youtube experts provide limited info
- 4 Chinese brand components are a challenge
- 5 How to succeed


## 1 The missing big picture demo series

When I started out exploring drone building, I could not find a "big picture" Youtube series or website that just showed me step-by-step how to get started with drones. The closest thing I found was the excellent ["Intelligent Drone System Overview" Youtube series from Intelligent Quads](https://www.youtube.com/playlist?list=PLy9nLDKxDN683GqAiJ4IVLquYBod_2oA6). I spent almost 2 months finally getting through that series (the core documentation consisted of 5 year old Youtube videos; I [documented in detail the missing/incorrect steps](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-10-SITL)).

The problem with that series was that it focused only on simulation. I wanted to start flying, not just simulate (and going from simulation to flying is not trivial). I just wanted someone to describe an exact reference implementation, so that I could buy the components they used and get the copter flying. There are many videos that claim to do this, but inevitably they leave out lots of details. And details are everything (these are complex flying machines). 

<!--
So I scoured the internet for any examples I could replicate, and then start collecting my notes into word .docx files and this wiki.  As time progressed, and I understood more, I started to focused on creating my own big picture and concept. Thus ZiptieAI was born.
-->


## 2 Open source software often means chaos

- *A Youtube expert explains [why open source projects fail](https://youtu.be/mozTuHAu1FE?t=278) (or just die a slow death)*.
- *"The key thing about open source, the developers are volunteers, so treat them with kid gloves". A quote from a tutorial video.* 

Open-source software developers are volunteers who (understandably) dont like to write documentation. In particular they dont like to write quick starts, getting started's, or reference implmenentation guides. The lack of documentation is particularly a problem because you sometimes have to "ziptie" together disparate components from many sources.

A great example of what I mean is my experience setting up an RC/receiver.  It took me 2+ days to setup an RC/RX. Nowhere have i seen overview diagram of the RC/TX components and the config process. I get the impression that the Youtube experts dont know. Below is my best guess.

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/56a48369-d5a8-4538-a1a9-2fa18a5d7466)

I documented my steps in [Gdrive](https://drive.google.com/drive/folders/1WlY6zvOpCwWWgh_mhLvZRCXwSPR9WZ7B) doc **2.1.3_(4.3-1)_TxRx_(SBEE)_tx12-rp1_v22_24.0401.docx**. Search for "Main steps". It took me 2 full days to get things running (I had to downgrade Python to 3.11, config the RP1 and RC with an old ELRS version first, and then upgrade to the latest version). The process is chaotic and complex. **I now understand why the bloggers always conveniently avoid ELRS configuration in their videos.**

I created the following diagram that summarizes the complete config required (see the docx for more detail; my diagram is the only such diagram I have ever seen):

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/5fd3c552-4650-40ff-8f18-6a6378484e86)


## 3 Youtube experts provide limited info

Professional drone youtube video bloggers are of limited help. Their job is to keep happy those manufacturers who send them free stuff and give them free expert advice. When you try to replicate what they did in a video, you discover that a lot of important details are missing (but they did get you to buy their sponsors drone stuff).  

<!-- 
For example, a famous expert create a "definitive" guide to RC/receiver configuration. He really helped me get an idea of what needs to be done. But his videos rarely provide the complete info I need to get things running. The following is a summary of his "definitive" "getting started" guide to setting up the RC/TX (the quotes are not exact). Note that
- Steps are not numbered.
- No overview of what we need to do.
- No system diagrams.
He has another video [Easiest Way To Flash and Bind ExpressLRS!](https://www.youtube.com/watch?v=MFFUsN9ZHSU&t=89s). He says he made this shorter video because viewers were complaining about the previous 40 min video. They just wanted something that showed how to do the basics (those lazy viewers just want to see how to get things working). He then talks about all the basics he wont cover in this video. :)
-->


#### An honest expert admits he almost gave up on OpenTX

In May 2024, I watched what was for me a very inspiring drone video: [Understanding OpenTX - What helped me the most](https://www.youtube.com/watch?v=w33syhcWsHM). During the first 3 minutes the author gives an honest summary of his (initially) very negative experience trying to configure OpenTX (the OS for the RC stick controller you use to control a drone). **He talks about how he almost gave up on tryhing to configure OpenTX.** 

After spending untold hours watching incomplete videos about OpenTx, and 2+ days configuring my own (with frustrating errors and confusing docs), I was so happy to hear an honest assessment of OpenTX (EdgeTX) that I bought him a $5 coffee! 

<!-- "Honest"? Spend enough time watching Youtube videos from drone experts who get the latest gadgets from the drone manufacturers for free, and you'll start to understand what I mean. -->



### 4 Chinese brand components are a challenge

Another aspect of the "Ziptie" philosophy is how to deal with the quality problems of mainland Chinese brand components in hobbyist drones. 

- For a newbie, a bad component can easily mean a week of effort. You have no idea where the problem could be.
- Sometimes you dont get honest info about bad components. 

#### Example: SpeedyBee products

SpeedyBee products are all the rage lately. Good advertising, cheap prices. Their F405 FC/ESC combination is kind of a standard. But I had some real problems with the SBee components:
  - F405 FC connector was faulty. I had to cut up the plastic on one to get the connection to work. 1+ days of effort. I almost bought a different FC. *The photo below shows the faulty connector (note my thumbnail size). For details about the problem, search for "problem discovered" in doc [3_(4a.5)-01_config_sbee_bf_(brodie)_v07_24.0414.docx](https://drive.google.com/drive/folders/16cQvZeg9Tn5vi9HwBhBT6V1BLeBhnLTC).* 
    - ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/fdf7c582-0c68-4e11-8870-c48a38bd4950)
  - F405 ESC pad for a wire to a motor came loose from the substrate. Its just hanging there.. still works, not sure how long. 
  - T-800 VTX was junk. It literally fell into 2 pieces when I took it out of the packaging (the same happened to some expert in a video; he said it was no big deal). My T-800 stopped working after a few flights. I swapped in a cheap Zeus, and it worked (and verified that I was not doing anything wrong with the T-800). *Below: The 2-piece T-800. It gets hot during operation. There was a piece of thermal tape (red square) that fell off. It was meant to absorb the excess heat from one of the chips (on the right).* 
    - ![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/ef344f1a-944f-4ce0-8c42-4ac164300242)


#### Amazon.com reviews and return notices are a huge help

Amazon warned me about the Speedybee F405 FC (see [Shopping list](https://github.com/terrytaylorbonn/auxdrone/wiki/Shopping-list)). I bought it anyway because its kind of the defacto standard. But in general you want to read product reviews on Amazon. When I mentioned the SBee quality problems in some forum (Ardupilot I think), the experts laughed at me for saying the the SBee FC was low quality. Until I posted the Amazon warning.


## 5 How to succeed


If you want to succeed in drones:
- Expect to spend a lot more time than you expected to make progress. Use forums and web search sites. Become a patreon subscriber of a few experts or buy coffees for them (some open source developers now suggest that you "buy a coffee" for them before they answer your question). Join a local drone club, remotely if physically is not possible.
- Look for specific instructions for specific harware. Buy hardware to fit the instructions. **ZiptieAI provides such info (WIP).**
- Document if you do anything special. You will need to know the details when something goes wrong or when you have to repeat something a few months later. **You can use ZiptieAI docx's as a template.**
- Have the **Ziptie mentality. If something doesnt work, then ziptie in something that does.** I spent several weeks trying to get Ardupilot running on both the FPV (small) and Pixhawk (large) drones (I got everything installed, but could not get the motors to turn). Everywhere I read that AP was better for beginners. I switched to PX4 (instead of AP) and things just worked. 


<!--
- There is nobody running the shop. Its a lot of Chinese components and open-source software with little real documentation (especially for beginners). 
- The Youtubers are probably your best source of info. But their presentations are often out of date, unorganized, and incomplete.
- **Wiki + docx's is the best doc format**. A drone is a very complex flying machine. All config details matter. Wiki + docx's can
  - Provide an global, organized big-picture view of the drone world. The blogger videos by comparison are at most organized into a bunch of playlists. There is no structured organization of their content.
  - Guide you step-by-step through complex startups.
  - Be maintained and updated easily (not possible with Youtube videos).
-->



<!--
After working with Chinese drone parts and open source SW for months, when I first started working with European STM32 products (some test boards and SW tools) a few months ago, I was (quite pleasantly) shocked by the quality of the HW, SW, and docs. 


*but their general attitude toward newcomers is sometimes almost hostile (recently I read a complaint from an expert about how he tires of telling newcomers the same things all the time; he did not appreciate my comment that they might consider documenting key required steps when configuring a drone)*. It reminds me of my former Russian colleagues in a Western software company I worked at in the mid 1990's in Russia. My colleagues (who were desperate to work under Western management for Western currency), in response to my typically Western claim that you have to make a product easier to user for the customer if you want it to be successful, matter-of-factly responded with the traditional (Soviet) thinking that customers who wanted to use our software had to be willing to spend the time to figure out how to use it.  



**20 years ago** building drones without assistance would have been next to impossible or would have required a lot more money and time (some of my comments below are a guess, because I did not try to build drones until early 2024).
- There was no Amazon prime. You need lots of small parts ASAP (see my [shopping list](https://github.com/terrytaylorbonn/auxdrone/wiki/Shopping-list)).
- Most parts are from China. 20 years ago they were probably a lot harder to get, if they even existed. If you bought western made parts, then the cost was probably much higher.
- You needed a lot more tech expertise. I imagine many critical components like GPS, IMU, receivers/transmitters, were much less capable, larger, and very complicated to set up.
- Very importantly: No Youtube or Youtube AI search. No stackoverflow or similar sites. 

**In 2024** you have all of the above. But one major thing is (rather surprisingly) still missing. A simple big picture getting started. I was quite surprised to find out how chaotic and unorganized the drone world is. So I put together this wiki. 
-->
<!-- 
- [1 Why its so difficult to get started in the quadcopter world](Why-ZiptieAI#why-its-so-difficult-to-get-started-in-the-quadcopter-world)
- [2 The arduous process I went through to setup an RC/receiver](Why-ZiptieAI#the-arduous-process-i-went-through-to-setup-an-rcreceiver)
- [Example: An expert's oversimplified "definitive guide" for RC/receiver config](Why-ZiptieAI#example-an-experts-oversimplified-definitive-guide-for-rcreceiver-config)
- [Mainland Chinese components](Why-ZiptieAI#Mainland-Chinese-components)
- [Summary](Why-ZiptieAI#summary)
-->

<!-- -------------------------------------------------------------------------

#### *1 Example: A "getting started" with drones video (with no details)*

The video [Watch these 56 minutes if you want to start flying FPV drones](https://www.youtube.com/watch?v=YFUZN3QIwJ0) is from one of my favorite bloggers/pilots. He has created some really great videos. But I spent an hour watching this video, and got little from it. Its fun to watch, and provides a lot of great general advice. But it provides no detailed documentation, no specific path to take (typical of youtube videos), and the last 2/3 is about racing. When you really start to build/fly, you don't need entertaining videos (especially about racing), but rather dry straight-to-the-point step-by-step guidance that enables you to get into the air ASAP. That is truly exciting. That is ZiptieAI (WIP).* 

## The Youtube blogger business model is to sell stuff
These youtube videos always seem to 
- Bypass the RC<>RX setup.  They just say "I cover that in another video". Then they use some old receiver that works with their old RC. Its because they dont want to bother trying to go through TX/RX config again.
- Not show the step by step for a single TX/RC.  They might show a bunch of RX's, and say "choose whatever you want". 

The ensuing confusion is good for sales: You end up buying RX's until you get something that works (and thats good for their sponsors that give them free stuff).
---------------------------------------------------------------- -->



