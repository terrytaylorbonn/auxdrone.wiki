25.0312 [Doc URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Main-doc-deployments) [Stack URLs](https://github.com/terrytaylorbonn/auxdrone/wiki/Stack-deployments) [Lab notes (Gdrive)](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO), [Git](https://github.com/terrytaylorbonn?tab=repositories)

<br>

# Overview

This page provides an overview of how I added the following tabs to a Vue stack frontend (FE) using only Copilot:
- "4 ApiDoc": Documents an API (implemented on an existing backend) by importing API annotations from the code.
- "5 DbApi": Allows API testing in the UI (call the API) in a customized UI interface.
- "6 SwaggerDoc": Allows API testing using Swagger in the UI.

Notes: 
- The backend runs on a free Render plan. Initial delays in REST responses can last 1 minute.
- "tab 7 Markdown" fails. 

<br>

# Screenshots (localhost)

The demos are very basic and need a lot of work, but prove the basic concepts. And all created with Copilot.

### 4 ApiDoc

Documents an API (implemented on an existing backend) by importing API annotations from the code (if you change the annotations, this page auto-changes).  I had to manually tweek some things (could not come up with a prompt that caused Copilot to give me what I wanted). Demo below needs scripts to autoformat btter, but demos the basic concept. I'm sure there are professional apps that do this, but I wanted to create a basic self-made version.


![image](https://github.com/user-attachments/assets/5d874caf-4162-49fa-9e7a-fe22727796d3)

### 5 DbApi

I told Copilot what the endpoint and the params were, and got this. Not bad. The API calls work.

![image](https://github.com/user-attachments/assets/1a19ccc3-d901-444c-bc54-99a0c83c45ce)

### 6 SwaggerDoc

Allows API testing using Swagger in the UI

![image](https://github.com/user-attachments/assets/8eebdbef-6b40-4ff3-b462-6ec31f2c0f52)

### 7 Markdown (fails)

The idea is to convert the swagger annotations to markdown files and then use these to create API docs. But for some reason importing markdown in Vue (used to create the site) seems to be rather complex. Maybe just forget this. Or try in the React version.

![image](https://github.com/user-attachments/assets/bc48aeea-73b9-4769-876e-1353d05efd01)

<br>


# Screenshots (render deployment, previous version)

Still need to deploy latest version. There are a few problems when deployed to Render that I still need to figure out.

![image](https://github.com/user-attachments/assets/5c008d8b-bb87-44b1-93d1-2293ae2e6d95)


