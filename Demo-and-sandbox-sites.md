24.1113

# Demo deployments

This page lists the domains and demo deployments (mostly API-related) for this epic 3 "GET A JOB" (API projects I have worked on in recent years were not public). Click on links (such as "[#120](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)") to open the Gdrive where the docx file (with "#120" for example in the filename) is stored. These are (at this stage) mostly basic examples to test out a lot of the current API and API_doc tools (especially those I did not have time for in the past). Later I will choose a few demos to "fill out".

## Demo deployments overview

<!--
- #1 Non-API sites (legacy ZiptieAI drone sites or sites not related to APIs)
- #2 Non-AWS sites (on platform (Railway, etc) or ZiptieAI subdomain) 
- #3 AWS sites (on platform (AWS) or ZiptieAI subdomain)

*Note: The wiki page organization shown below was chosen because a major focus for me is AWS (including certification). I wanted to keep all things AWS in a single group.*
-->

![image](https://github.com/user-attachments/assets/a79433cf-b4cc-474b-acb4-f6cf3bcbf02a)

## #3 (2.1) AWS 

**ZiptieAI subdomain sites** (the end deployment goal)


  - *24.1113 [2_#234_(OK)_node_express_api_ec2_ssl_nginx_SCALE-UP-SAAS_v01_24.1113.docx](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO) shows how I got **[https://free.ziptieai.net](https://free.ziptieai.net/) up and running** following by an excellent demo from Scale-UP SaaS (now need to use what I learned to fix #108 django website).*
  - [django.ziptieai.net](http://django.ziptieai.net) *([#120](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1); EC2; WIP; routes to nginx; use http for now 24.1111; #227b is not an example for setting up the SSH, since it was LightSail and used Bitnami commands to configure SSH; need an example for this for EC2)*
  - [swagger.ziptieAI.net/api-docs](https://swagger.ziptieai.net/api-docs/) *([#227b](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO))*

AWS subdomains/IPs *(usually the initial deployment; most of these probably halted/deleted to save costs; in any case, the referenced docx shows the setup)*
- ![image](https://github.com/user-attachments/assets/b0598afc-4e7b-4ceb-801c-9af37368d269) *([#51](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)) (web app, EBS)*
- ![image](https://github.com/user-attachments/assets/611da30f-6515-4908-a978-5a75e325f836) *([#225](https://drive.google.com/drive/folders/1-Adawag9uA8_bq-hDF-nOuPYaRLz1eEO)) (GPT EC2 swag node )*


## #1 Non-API

Legacy docs from ZiptaiAI domains
- [ziptieai.com](https://ziptieai.com/) *(AI drones main site; Jekyll, outdated; github ttbiz2)*
- [docs.ziptieai.com](https://docs.ziptieai.com/)  *(AI drones docs; ReadTheDocs (Sphinx); github ttbonn)*

Website deployments on AWS (not a priority; API docs are)
- [ziptieai.org](https://www.ziptieai.org/) *(Wordpress on AWS Lightsail (switch to swagger-friendly Django))*


## ZiptaiAI domains
- [ziptieai.com](https://ziptieai.com/) (Squarespace) 
- [ziptieai.org](https://www.ziptieai.org/) (Squarespace)
- [ziptieai.net](http://www.ziptieai.net/) (AWS Route53)




## #2 (1.4) Non-AWS  
*Gitbook, Railway, etc. These are often easy initial test deployments.*

ZiptieAI subdomains
  - [scalar.ziptieai.com/reference](https://scalar.ziptieai.com/reference) *(Scalar.com swagger) ([#121](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1)??)*
  - [gitbook.ziptieai.com](https://gitbook.ziptieai.com/webinar-test-site/group-1/page-2) *(Gitbook swagger; messy URL; $79/month for custom URL ??)* *([#229](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1))* 


Platform subdomains (often first deployment)
  - [swaggerrailway-production.up.railway.app/api-docs](https://swaggerrailway-production.up.railway.app/api-docs/) *([#49](https://drive.google.com/drive/folders/10DmECWJQSQHbhIcLKPzCyONh3hGcdeq1))*



---



This (outdated) image shows 
- URLs organized by domain/subdomains
- Wiki
- Gdrive

![image](https://github.com/user-attachments/assets/5c056429-17fc-493b-b4e4-2395054afc18)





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