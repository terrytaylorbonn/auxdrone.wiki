25.0307 [Doc URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-doc-deployments) [Stack URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Stack-deployments) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), [Git](https://github.com/terrytaylorbonn?tab=repositories)

This page describes FE/BE (frontend/backend) concepts. This is my own conceptual understanding (best guess). I wrote this because I did not find any similar explanation.

![image](https://github.com/user-attachments/assets/756ab7a7-21b5-47cb-a7de-9f08a7bd28ac)


TOC
- Overview
- 1 1 FE (using [#273](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) as an example)
  - 1.1 browser-based FE compared to windows app
  - 1.2 why a browser?
  - 1.3 FE requirements
  - 1.4 FE setup (vue)
- 2 BE (todo)

<br>

# Overview


![image](https://github.com/user-attachments/assets/f9ac3925-58d1-49f5-aa59-043fb45478a9)




Another viewpoint.


![t1-3_components_v01_25 0122 drawio](https://github.com/user-attachments/assets/070cba66-ce2c-42f5-956d-2223afb62d47)




<!-- My initial thinking is there will be 9 possible stages of building the infrastructure, API, and API docs:  -->

- 1 Backend
- 2 DB
- 3 REST API
- 4 Frontend (integrates the REST API)
- 5 Swagger 
- 6 GraphQL backend
- 7 GraphQL UI 
- 8 API docs (for complete REST API descriptions (what swagger does not cover) or for GraphQL)
- 9 AIEO (AI engine optimization)




<br>

# 1 FE (using [#273](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) as an example)

![image](https://github.com/user-attachments/assets/b33d2a8f-f3bd-4f64-9a5c-8c156f075ffd)

 
## 1.1 browser-based FE compared to windows app

a couple of AI blurbs: 
- Vue is an open-source JavaScript framework for building user interfaces (UIs) and single-page applications (SPAs). It's used to develop websites and web apps. 
- React is a JavaScript library primarily used for building user interfaces, particularly for single-page applications where content updates frequently without requiring a page reload. .... the UI is divided into independent and reusable pieces (components).

left: vue front end (FE).
right: windows app.

![image](https://github.com/user-attachments/assets/9d859962-8a97-4bc2-90b8-daf928cb83a2)

<br>

## 1.2 why a browser?

- HTTP connection to BE (backend), DB, other computers. before HTTP(S) it was really hard to connect securely to a remote computer. 
- browser = vm. shielded from os
- javascipt allows programming. run dev (not compile). browser tab = app.

![image](https://github.com/user-attachments/assets/b745656f-bac8-410f-b8b5-23a55de7edaf)

<br>

## 1.3 FE requirements


FE should feel like windows app. to appreciate what this means, think about the evolution of a windows app.

- (left) at first in 1980s only had a screen with fixed lines of text. DOS.
- (middle) then added pixelation (not sure what tech term for this is) and graphics, where the OS adjusts pixels to show graphics and fonts in any format anywhere on screen (grayscaled pixel corners, etc).
- (right) with windows you had multiple apps displayed on screen at one time. with popup windows you could move, etc. that was a revolution (early 90s?). its all taken for granted nowadays.

![image](https://github.com/user-attachments/assets/bfea54bb-5dee-49b5-ad97-871a9775284e)

need same windows functionality in the browser

- should have look and feel like windows app
- app is running locally (in a browser tab), only goes to backend when need something (and only retrieve that something)
- has popups, toolbar, independent components (react, vue)
- fits to screen, auto adjust, fonts adjust, etc. (bootstrap)

a browser tab corresponds to a single app window in windows.

![image](https://github.com/user-attachments/assets/cab75cd4-16f1-41a1-87aa-1e6e18dbe149)

<br>

## 1.4 FE setup (vue)

Use #273 as example. Vue front end. 

- index.html. browser entry point.
- main.js. describes
  - App.vue. defines
    - navbar (top of dialog)
    - routerview (dialog main part that changes when path changes)
  - Router.

“Router” merely changes the routerview contents (usually in “react”ion to a button being pressed, etc) 
- router/index.js defines all the “routes” (views that are displayed for url paths).
- each (router)view (conveniently referred to as “components” at times) defines the components that make up that (router)view.
- components (Hero, HomeCards, JobListings).


![image](https://github.com/user-attachments/assets/659d291c-f63b-4de6-bd2b-55c280e61af3) ![image](https://github.com/user-attachments/assets/074e6222-073d-48c6-add4-f4aea14a3bdc) ![image](https://github.com/user-attachments/assets/e2790efc-a8cd-438d-880f-962c841adfd3)
    

how vue structure (right) corresponds to browser frontend (left) requirements as described in (3).

![image](https://github.com/user-attachments/assets/0de01000-da36-4c68-9a18-c24355b46187)

![image](https://github.com/user-attachments/assets/09985482-984c-432f-9d40-6209c5b82802)


<br>

# 2 BE (todo)
