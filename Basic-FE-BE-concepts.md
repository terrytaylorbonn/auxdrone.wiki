




1.4 FE setup (vue)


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


![image](https://github.com/user-attachments/assets/659d291c-f63b-4de6-bd2b-55c280e61af3)


![image](https://github.com/user-attachments/assets/da7a16a5-7f86-4757-8640-a156d8904d4f)
    

how vue structure (right) corresponds to browser frontend (left) requirements as described in (3).

![image](https://github.com/user-attachments/assets/0de01000-da36-4c68-9a18-c24355b46187)


2 BE (todo)
