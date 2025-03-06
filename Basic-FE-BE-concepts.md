








## 1.3 FE requirements

recall the early dev of windows

FE should feel like windows app. to appreciate what this means, think about the evolution of a windows app.

- (left) at first in 1980s only had a screen with fixed lines of text. DOS.
- (middle) then added pixelation (not sure what tech term for this is) and graphics, where the OS adjusts pixels to show graphics and fonts in any format anywhere on screen (grayscaled pixel corners, etc).
- (right) with windows you had multiple apps displayed on screen at one time. with popup windows you could move, etc. that was a revolution (early 90s?). its all taken for granted nowadays.

![image](https://github.com/user-attachments/assets/bfea54bb-5dee-49b5-ad97-871a9775284e)

need same windows functionality in the browser

- should feel like windows app
- app is running locally, only goes to backend when need something
- has popups, toolbar, independent components (react, vue)
- fits to screen, auto adjust, fonts adjust, etc. (bootstrap)

![image](https://github.com/user-attachments/assets/cab75cd4-16f1-41a1-87aa-1e6e18dbe149)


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


![image](https://github.com/user-attachments/assets/659d291c-f63b-4de6-bd2b-55c280e61af3) ![image](https://github.com/user-attachments/assets/0076be85-40f8-4ced-943c-a4e09d4b85f5)
    

how vue structure (right) corresponds to browser frontend (left) requirements as described in (3).

![image](https://github.com/user-attachments/assets/0de01000-da36-4c68-9a18-c24355b46187)


# 2 BE (todo)
