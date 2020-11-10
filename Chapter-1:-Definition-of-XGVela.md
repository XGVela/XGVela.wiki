**[< <  Back to architecture content](https://github.com/XGVela/XGVela/wiki/Architecture-Document)**

# **Tracking Info**
* Author: Qihui Zhao
* Email: zhaoqihui@chinamoile.com
* Version: 0
* This page shows the newest version of doc. To review and leave comments, please go to: [https://docs.google.com/document/d/1EKPLjpU0aoZTS7-g1idMp012BxgZZmyvy7FfD7MxhMM/edit?usp=sharing](https://docs.google.com/document/d/1EKPLjpU0aoZTS7-g1idMp012BxgZZmyvy7FfD7MxhMM/edit?usp=sharing)
* Reviewer: Xun Pan(IBM)


***

# **Chapter 1: Definition of XGVela**

`This document contains definition of XGVela. It covers summary of XGVela capabilities, figure of XGVela architecture, definitions of XGVela and project scope.`

XGVela is a telecom cloud native PaaS platform designed to provide PaaS capabilities needed in the upper application software, network element development, operation and maintenance.

XGVela could contains the following capabilities:
* NF/application related common microservice functional components: these components are functional units of NF/application, which can implement one or multiple functions of NF/application. The components could be common among different vendors, such as database, load balancer, firewall etc., or could be common among different NF/applications but unique for vendors/operators, such as customized UI, common NF microservices, etc. 
* Observability and management capabilities: these capabilities would provide observability and management for resources, PaaS components and NFs/applications, which include performance management, logging, alarm, configuration management, tracing, etc.
* Infrastructure related capabilities: these capabilities could help to enable infrastructure abilities, such as hardware acceleration, and make them available as PaaS capability.
* PaaS management capabilities: these capabilities are related to lifecycle management of PaaS components, which may include image repository, LCM, etc.

## 1.1 High-level architecture and definition of XGVela

Considering that there are many open source and commercialized implementation of PaaS and cloud native technologies, we category the above capabilities into three categories, which has been shown in the following figure: Telco PaaS (green), Adaptation Layer (yellow), and General PaaS (blue).

![figure 1: High-level architecture diagram of XGVela](https://github.com/XGVela/XGVela/blob/master/figure/high-level%20architecture%20diagram.PNG)

figure 1: High-level architecture diagram of XGVela

** Definition of General PaaS (blue block in figure 1):**
* A software platform orchestrated by kubernetes 
* Provide environment and mechanism to run/manage applications and its associated services 
* Provide abstracted capabilities/services to develop, manage and provide add-on values to applications through standard APIs with standard procedures 
* Existing CNCF and open source projects 
* Mostly be used to support non-telco services

**Definition of Adaptation layer (yellow block in figure 1):**
* Adaptation/enhancement for General PaaS to be used within telco scenarios
* Prefer to be implemented in the form of plug-ins, drivers and other non-invasive ways
* Be used together with General PaaS

**Definition of Telco PaaS (green block in figure 1):**
* A software/service category on top of general paas to be used in developing, managing telco functions 
* Provide capabilities/services to be used to support development and management of telco services including 5G-Core, 5G-RAN, telco value-add service and other telco/5G beyond functionalities

## 1.2 Scope f XGVela
* Select the required General PaaS, analyze gaps with telecom requirements based on specific use cases
* Take the gap between telecom requirements and General PaaS as input of adaptation layer, implement adaptation layer for general PaaS
* Explore Telco PaaS use cases, functionalities and realize them
* Define APIs, models, workflows of XGVela platform
* Do platform functionality testing, and joint testing with other community and products 





