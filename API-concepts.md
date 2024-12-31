24.1228


<!-- 
![image](https://github.com/user-attachments/assets/17960478-2ef9-4c99-84ad-0d2eaef87a1d)
This page describes the goals and concepts (the "what" and "why") of the API sandbox. See also
- [API/API-doc examples](https://github.com/terrytaylorbonn/auxdrone/wiki/API-and-API%E2%80%90doc-examples)


<br>

## Goals
Create hands-on demos for 
- API docs
- API dev
- Frontend / Backend dev

<br>

-->



The following (WIP) is a conceptual overview of the historical development of APIs (I will gradually how API docs and tools developed during each stage).
- 1 Terminal (client) and mainframe (server)
- 2 PC screen (no windows) to mainframe
- 3 PC browser via HTTP to webserver
- 4 Client/server "REST" APIs
- 5 Client/server adds state
- 6 The client adds windows
- 7 GraphQL (vs REST)

<br>


### 1 Terminal (client) and mainframe (server)

In the beginning there were dumb terminals and mainframes.

![image](https://github.com/user-attachments/assets/7a040864-bb99-447d-a96f-772379446d88)

<br>


### 2 PC screen (no windows) to mainframe

The first PCs had just a text screen (no windows). You'd run a terminal program to access a mainframe.

![image](https://github.com/user-attachments/assets/8ae14a3e-5996-4785-9e69-917f93f0d8be)

<br>


### 3 PC browser via HTTP to webserver

The web browser was basically a PC within a PC that could easily link to a webserver using HTTP.

![image](https://github.com/user-attachments/assets/33ab9c8d-34ca-413a-ac5a-ab310d7dba3e)

<br>


### 4 Client/server "REST" APIs

The web client/browser/HTTP concept was then used as the basis for "REST" APIs that connected PC client frontends to server backends (for some reason all intros to this topic start with a ridiculously complicated discussion of "REpresentational State Transfer" concepts that no reader understands). 

![image](https://github.com/user-attachments/assets/44db5a67-9b4c-4c7c-b41b-4c1bbfb212fc)

<br>


### 5 Client/server adds state 

REST APis were great because they were simple and perfect for viewing web pages. But as those pages because apps, it became important to maintain state while moving between pages, which spawned the dev of tools such as React (see the MERN stack demo in [Deployment history](Deployment-history)). 


<br>

### 6 The client adds windows

Eventually client web apps needed windows, separate areas within the browser that were independent of each other (just like windows). 

![image](https://github.com/user-attachments/assets/43d04cc4-bceb-4aef-a2a4-ee7bb8d37401)

<br>


### 7 GraphQL (vs REST)

(I will add GraphQL to this wiki in the future). The problem with REST APIs is that you cant specify exactly what info you want to send/receive to/from an endpoint. With GraphQL you specify exact what you want. The GraphQL Apollo Server interacts with the backend with traditional REST API (at least this is my best guess of how it works; dont expect to get such a clear explanation anywhere from the GraphQL website). 

![image](https://github.com/user-attachments/assets/3e961558-2d3b-4ad7-84d6-870b7fa60c18)



<br>
<br>











<!-- ![image](https://github.com/user-attachments/assets/588a9cf4-5ff9-4ef3-9a9a-8e8b5e543161)
-->