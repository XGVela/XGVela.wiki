**[< <  Back to architecture content](https://github.com/XGVela/XGVela/wiki/Architecture-Document)**

# **Tracking Info**
* Author: Qihui Zhao
* Email: zhaoqihui@chinamoile.com
* Version: 0
* This page shows the newest version of doc. To review and leave comments, please go to: [https://docs.google.com/document/d/1LE2EbQTY8SF9dUf8oNv8s8PjO6bPz43W_L4Uh1oniZQ/edit?usp=sharing](https://docs.google.com/document/d/1LE2EbQTY8SF9dUf8oNv8s8PjO6bPz43W_L4Uh1oniZQ/edit?usp=sharing)
* Reviewer: Xun Pan(IBM)


***


# **Chapter 0: Introduction**

## 0.1 Why need cloud native PaaS in telecom industry

`This section describes why need cloud native PaaS for telecom industry.`

Telecom operators' revenue growth in traditional business areas is weak, and they need to seek new breakthroughs in innovation fields. Flexibility and fast online new services will be the key to achieve new revenue streams. The traditional 2G/3G/4G network mainly serves individual users. The network design is less differentiated and more unified, and its business experience guarantee often relies on the network to do its best. In the era of 5G and the future Internet, users of the 2B industry need differentiated and customized services. The accelerated digital transformation of the industry puts forward higher requirements for network flexibility.

At present, the telecommunication network has the following problems:
1.	Inflexible network functions due to monolith architecture: monolithic network functions are inflexible when upgrading, scaling in/out, generating new network.
2.	Capability of cloud platform is relatively single, which mostly provide only infrastructure resources: pure infrastructure resource is not able to support convenient innovation of applications/ network functions. It requires NF/App to implement some duplicated functionalities, such as observability, monitoring, which are not related to core NF/App logics and cost a lot of effort.
3.	Development and operation processes are complex, costly and slow: the business processes of existing telecommunication network elements strictly follow the sequence of requirements analysis, design, encoding, integration, testing and delivery. Product delivery duration is usually calculated by month. Future network use case/ scenario is changeable. Customer requirements may be unclear at the beginning and would continuously change as service grow. Traditional development and management processes needs improvement to be more automatic.

With the rise of cloud native technology, container, microservices, Devops, low coupling back-end services and other technologies and concepts have some advantages in solving the above problems. 

At present, the telecom industry has seen advantages and disadvantages of cloud native. It is generally believed that the telecom network is gradually evolving towards the cloud native, although there are challenges in terms of technology implementation and architecture adjustment. It is a good time for all telco operators, telco vendors, IT cloud providers to work together to explore the method of cloud native evolution within telecommunication industry. And we think a flexible cloud native PaaS platform specially designed for telco industry could help to implement cloud native technology and concept in telecommunication network.

Within this document, the architecture and telco-featured functionalities of XGVela, which is a telco cloud native PaaS platform, would be explored. This document would cover the platform definition, telco PaaS requirement analysis, open source software selection, gap analysis. We hope to provide XGVela’s core architecture and instruction for future platform implementation with this document.