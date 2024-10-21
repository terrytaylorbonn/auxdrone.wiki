![image](https://github.com/user-attachments/assets/a1b0eadd-0cef-4531-b63f-a7b848918d98)

<!-- [Epic 6 Project management](Epic-6-Project-management) added (includes **[APIs/SDK docs](https://github.com/terrytaylorbonn/auxdrone/wiki/Part-63-APIs)**.* -->

*Recommended recent links of interest:*
- *24.1013 [Epic 6 "Get a job"](Epic-6-Get-a-job). My focus for the foreseeable future.* 
  - *[AWS](Part-62-AWS).*
    - *[**62.1 Learning approach / DVA-C02**](https://github.com/terrytaylorbonn/auxdrone/wiki/61.0-DVA-C02)*
    - *[62.2 Completed demos (videos)](Part-62-Cloud-Python) (demos I've done on my AWS account)*
    - *[62.4 CodeCatalyst OK](Part-62.4-AWS-Code-Catalyst) (awesome AWS CI/CD tool.. 3/3 demos worked on my aws)*
  - *[Python / Javascript](Part-62b-Python) (TODO).*
  - *[APIs / API docs](Part-63-APIs).*

<!-- - *[62.5 AWS Patterns](Part-62.5-AWS-Patterns) (My future intro via examples to AWS, after I have learned more ropes...)* -->

---

- *24.1014 [62.4 AWS CodeCatalyst](Part-62.4-AWS-Code-Catalyst). With no prior experience, deployed 2 CI/CD pipelines in one day. Awesome tool.*
- *24.0818 [Epic 5 Advanced autonomy](Epic-5-Advanced-autonomy) added (includes [Kalman KK](https://github.com/terrytaylorbonn/auxdrone/wiki/20-Kalman-KK) (KK = Kamikadze)).*
- *24.0803 [(Blog) Simplified/verified version of Nvidia (Dusty) AI fundamentals course](Blog#240730-0803-simplified-version-of-nvidia-dusty-ai-fundamentals-course)*.
- *24.0730 [(Blog) Nano object interference works on my home office Kyiv setup](Blog#240730-dusty-demos-s3e2--image-classification-inference-works-on-nano-in-kyiv)*.
- *24.0703 [(Blog) SIH + object detection + mission interrupt working](Blog#240703-sih--object-detection--mission-interrupt-working--big-milestone)*.
- *24.0626 Created a [Youtube playlist for ZiptieAI](https://www.youtube.com/playlist?list=PLmnFkPProsgNIudvrzATlQk4UHZL5kDlg).*<br>
- *24.0619 First successful AI object recognition (of a person) flight test [**(video)**](https://drive.google.com/file/d/1-6VjV4IWqmLufwK3L3T3u-JGvlRBZUGo) ([**blog**](https://github.com/terrytaylorbonn/auxdrone/wiki/Blog#240619-evening--first-successful-ai-object-recognition-person--cc-forces-land--outdoor-test-)) ([wiki page](7.2.2-Pix6c-PX4-AI-JNano-flight-build-test-in-outdoors)) ([Gdrive](https://drive.google.com/drive/folders/1eVXk6uqvKbY8qdOTGVSPfAdQDtaJMwVY)).* 



<!-- 

- *24.0724 [(Blog) Working on Nvidia Jetson Nano examples (image classification, object detection, semantic segmentation)](Blog#240723-nano-ai--dusty-demos)*.

ZiptieAI (a work-in-progress that I started 6 months ago) provides detailed instructions and conceptual guidance for building AI drones. I worked without assistance and with no prior experience with drones/AI. Therefore this wiki has been modified constantly, but now the organization and concepts are fairly stable.-->

I started the [ZiptieAI wiki](https://github.com/terrytaylorbonn/auxdrone/wiki) (and [Gdrive**](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm)) in early 2024 to organize the detailed instructions and conceptual guidance I was creating for building AI drones (I was updating/rewriting instructions I found in the internet). Since I had no prior experience with drones/AI and I worked without assistance, the wiki has been a very "dynamic" work-in-progress. However, recently the organization and concepts have finally stabilized. <!-- This wiki (WIP) describes in detail what I did (without assistance and no prior experience). -->

** *Note that at this stage the Gdrive docx files are mostly my lab notes. I scoured the internet for any demos I could get working (without assistance), and noted down the (often many) missing details. So these files are sometimes a bit chaotic. I still need to clean up these documents (a big job).*

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/70e62137-ad06-4ee0-9e8f-01a77ac879d5)

<!--
When I started, I needed something like ZiptieAI, but never found it. So I decided to create it. My approach was to
- 1 Research existing docs.
- 2 Duplicate any hands-on tutorials that I could get working.
- 3 Document in detail and (most importantly) create a logical explanation of the core concepts. 
-->

If you want to get started right now building your first drone, then skip to **[Getting into the air ASAP](https://github.com/terrytaylorbonn/auxdrone/wiki/Getting-into-the-air-ASAP)**.

<!--
 for detailed step-by-step instructions to
- Build/fly your first 2 drones (reference implmentations of a small FPV drone and a larger AI drone)
- Add AI to the larger drone
-->

The following is a quick intro to ZiptieAI and this wiki: 

<!-- 
  - [The ZiptieAI project](The-ZiptieAI-project) 
  - [Why the name ZiptieAI?](https://github.com/terrytaylorbonn/auxdrone/wiki/Why-the-name-ZiptieAI)

-->


- [The race](The-race)
- [Why (you need) ZiptieAI](Why-(you-need)-ZiptieAI)
- [Why (I created) ZiptieAI](Why-(I-created)-ZiptieAI)
- [Wiki organization) (6 epics)](Wiki-organization)
- [Blog](Blog)


------------

*Note: There are also 2 websites that are (for now) just (probably out-of-date) placeholders:*

- *[ZiptieAI webpage](https://ziptieai.com/). A short overview page.*
- *[Docs website](https://docs.ziptieai.com/). Drone/AI process documentation site. For now this is just a skeleton site (its out-of-date).*


<!-- =======================================================================

- **[This wiki](https://github.com/terrytaylorbonn/auxdrone/wiki)**.  The most up-to-date info.
- **[Gdrive](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm)**. Contains the core step-by-step (draft) documents (.docx) that provide the detailed info required to DIY.  



*I have rearranged the Git topics several times. So you may notice page headings that dont match the "TOC" on the right. I'll fix this later (page name changes are problematic).*


- [Latest progress](Latest-progress) (this is basically my personal blog)
- [Project sites](Project-sites)
- **[Wiki organization](Wiki-organization)** 
- [Why ZiptieAI?](Why-ZiptieAI)
- [Why the name ZiptieAI?](Why-the-name-ZiptieAI)


*One of the main goals ZiptieAI is to avoid [the rabbit holes of getting started with drones](https://www.youtube.com/watch?v=YFUZN3QIwJ0). Note that the linked youtube is fun to watch, and provides a lot of great general advice. But it provides no detailed documentation, no specific path to take (typical of youtube videos), and the last 2/3 is about racing. When you really start to build/fly, you don't need entertaining videos (especially about racing), but rather dry straight-to-the-point step-by-step guidance that enables you to get into the air ASAP. That is truly exciting. That is ZiptieAI (WIP).*  -->

<!-- (note the link to [Radiomaster TX16S Beginner's How To Series](https://www.youtube.com/playlist?list=PL1fGEpsCNIpYLt6lJq8HiRf6XE5-t0mST)) -->
