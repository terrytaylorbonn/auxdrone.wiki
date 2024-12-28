24.1228

This page describes the goals and concepts (the "what" and "why") of the API sandbox. See also
- [API/API-doc examples](https://github.com/terrytaylorbonn/auxdrone/wiki/API-and-API%E2%80%90doc-examples)


<br>

## Goals
Create hands-on demos for 
- **API docs**. Recommend and demo optimal solutions for any project.
- **API dev**. I want discover and modify API endpoints myself.
- **Frontend / Backend dev**. Key to understanding how it all fits together is hands-on with full stack dev (such as MERN).

<br>

## Concepts (what we are trying to do)

On the main wiki page is the following saying.  

![image](https://github.com/user-attachments/assets/17960478-2ef9-4c99-84ad-0d2eaef87a1d)

One reason the above is true is because rarely does a conceptual presentation tell you what we are doing and why. After a lot of hands-on while building this wiki, I'd summarize the main concepts (the "what" and "why") as follows (the following is my original material) with this historical summary of client/server (the following is not 100% chronological):

<br>


### 1 Terminal (client) and mainframe (server)

Before PCs there was dumb terminal access to a mainframe.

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


### 4 PC (browser) app via HTTP to (web)server ("REST") API

The web client/browser via the web protocol (HTTP) concept was then applied to brower (not PC) apps connecting to an API on the webserver.

*Note: A REST API basically is using the HTTP protocol that was designed for webpages as the basis for PC<>Server_API interface. The experts always come up with the ridiculously complex "REpresentational State Transfer" as the meaning of REST (I think almost nobody understands what this really means).* 

![image](https://github.com/user-attachments/assets/44db5a67-9b4c-4c7c-b41b-4c1bbfb212fc)

<br>


### 5 PC (browser) windows (React) via HTTP to (web)server API

The PC got windows, and naturally the browser apps also needed windows. Facebook came up with React so that you had a facebook screen with multiple "windows" (React components). **This corresponds to the MERN stack demo shown in [Deployment history](Deployment-history).**  


![image](https://github.com/user-attachments/assets/43d04cc4-bceb-4aef-a2a4-ee7bb8d37401)

<br>


### 6 GraphQL (vs REST)

(I will add GraphQL to this wiki in the future). The problem with REST APIs is that you cant specify (very much) what your want. You choose an endpoint and you get the result. GraphQL allows you to specify only what you want, and the Apollo Server "extracts" from the REST API. At least this is my guess of how it works. Dont expect to get such a clear explanation anywhere from the GraphQL website or demos. 

![image](https://github.com/user-attachments/assets/3e961558-2d3b-4ad7-84d6-870b7fa60c18)



<br>
<br>











<!-- ![image](https://github.com/user-attachments/assets/588a9cf4-5ff9-4ef3-9a9a-8e8b5e543161)
-->