24.1117 [(Gdrive)](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm)


This page lists the web/API/doc test deployments for the "GET A JOB" epic. **I will gradually "fill out" these "skeleton" deployments** (my focus for now is the mechanics of building these sites). Click on the docx # link (such as "[#220](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)") to open the Gdrive for that docx. 

**[\_\_deployment_history_.docx](https://drive.google.com/drive/folders/1HrzLExPTAL5PIKx_j_y0GJ6_RANR8Tjm)**

## #1 Drone sites 
- [ziptieai.com](https://ziptieai.com/) (Squarespace) *(AI drones main site; Jekyll, outdated; github ttbiz2)*
- [docs.ziptieai.com](https://docs.ziptieai.com/)  *(AI drones docs; ReadTheDocs (Sphinx); github ttbonn)*
- [ziptieai.org](https://www.ziptieai.org/) (Squarespace) *(Wordpress on AWS Lightsail (switch to swagger-friendly Django))*
- (WIP) [ziptieai.net](http://www.ziptieai.net/) (AWS Route53)

## #2 ZiptieAI subdomains 
*(usually hosted on AWS)*
- **(2) [django.ziptieai.net](http://django.ziptieai.net)** *([#220](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)) (Django on EC2 with ziptieai.net domain and SSL; used SSL config directions from ([#234](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO))) 24.1114*
- **(1) [free.ziptieai.net](https://free.ziptieai.net/)** *([#234](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)) (nodejs express site on ec2 with ssl, nginx, and ziptieai.net subdomain) 24.1113*   
- [swagger.ziptieAI.net/api-docs](https://swagger.ziptieai.net/api-docs/) *([#227b](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO))*
- [scalar.ziptieai.com/reference](https://scalar.ziptieai.com/reference) *([#121](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)??) (Scalar.com swagger)*
- [gitbook.ziptieai.com](https://gitbook.ziptieai.com/webinar-test-site/group-1/page-2) *([#229](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)) (Gitbook swagger; messy URL; $79/month for custom URL ??)* 


## #3 AWS subdomains 
*(usually initial test deployments)*
- (STOPPED) ![image](https://github.com/user-attachments/assets/b0598afc-4e7b-4ceb-801c-9af37368d269) *([#51](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)) (web app, EBS)*
- (STOPPED) ![image](https://github.com/user-attachments/assets/611da30f-6515-4908-a978-5a75e325f836) *([#225](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)) (GPT EC2 swag node )*
ZiptieAI subdomains

## #4 Other sites (not AWS, not ZiptieAI)  
*(Gitbook, Railway, etc; usually initial test deployments)*
- [swaggerrailway-production.up.railway.app/api-docs](https://swaggerrailway-production.up.railway.app/api-docs/) *([#49](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1))*

<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>

---



This (outdated) image shows 
- URLs organized by domain/subdomains
- Wiki
- Gdrive

![image](https://github.com/user-attachments/assets/5c056429-17fc-493b-b4e4-2395054afc18)




<!--

## Demo deployments overview

- #1 Non-API sites (legacy ZiptieAI drone sites or sites not related to APIs)
- #2 Non-AWS sites (on platform (Railway, etc) or ZiptieAI subdomain) 
- #3 AWS sites (on platform (AWS) or ZiptieAI subdomain)

*Note: The wiki page organization shown below was chosen because a major focus for me is AWS (including certification). I wanted to keep all things AWS in a single group.*

![image](https://github.com/user-attachments/assets/a79433cf-b4cc-474b-acb4-f6cf3bcbf02a)

-->

<!--
 This is a WIP, but right now the following URLs are available (the examples are absolute basic.. I have not started part (3) yet).
- ziptieai.com (Squarespace) 
  - [ziptieai.com](https://ziptieai.com/) (Jekyll, outdated) 
  - [docs.ziptieai.com](https://docs.ziptieai.com/) (ReadTheDocs (Sphinx)) 
  - [scalar.ziptieai.com/reference](https://scalar.ziptieai.com/reference) (Scalar.com swagger) 
  - [gitbook.ziptieai.com](https://gitbook.ziptieai.com/webinar-test-site/group-1/page-2) (Gitbook swagger; messy URL; $79/month for custom URL ??) 
- ziptieai.org (Squarespace)
  - [ziptieai.org](https://www.ziptieai.org/) (AWS Lightsail + Wordpress (need to switch to swagger-friendly Django)
- ziptieAI.net (AWS Route53) 
  - [swagger.ziptieAI.net/api-docs (sandbox)](https://swagger.ziptieai.net/api-docs/)
- [railway](https://swaggerrailway-production.up.railway.app/api-docs/) #49
-->