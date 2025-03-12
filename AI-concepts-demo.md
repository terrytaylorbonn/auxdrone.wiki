25.0312 [Doc URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-doc-deployments) [Stack URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Stack-deployments) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), [Git](https://github.com/terrytaylorbonn?tab=repositories)

# Overview

This page describes how I created a stack frontend (FE) with Copilot that 
- (tab "4 ApiDoc") documents an API (implemented on an existing backend) by importing API annotations from the code, 
- (tab "5 DbApi") allows API testing in the UI (call the API) in a customized UI interface, and 
- (tab "6 SwaggerDoc") allows API testing using Swagger in the UI.

Notes: 
- The backend runs on a free Render plan. Inital delays in URL responses can take 1 minute.
- In "tab 7 Markdown" the idea was to convert the swagger annotations to markdown files and then use these to create API docs. But Vue (used to create the site) and markdown together is problematic... need to solve some errors.

# Screenshots (localhost)

![image](https://github.com/user-attachments/assets/c97dab86-b1fe-4d84-8822-6a993a35a662)

![image](https://github.com/user-attachments/assets/bb888054-134d-441d-81f0-1852fb084fac)

![image](https://github.com/user-attachments/assets/659e3323-dbed-4c49-8ed2-3b350c96385c)

![image](https://github.com/user-attachments/assets/bc48aeea-73b9-4769-876e-1353d05efd01)

# Screenshots (render deployment)

Still need to update this. There are a few problems still need to figure out.

![image](https://github.com/user-attachments/assets/59e8c7cb-a21f-46af-91ff-6233f662ad87)


