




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


    

how vue structure (right) corresponds to browser frontend (left) requirements as described in (3).

 

2 BE (todo)
