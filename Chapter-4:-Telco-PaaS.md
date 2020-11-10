# Tracking Info
* Author: Sandeep Karkala
* Email: sandeep.karkala@mavenir.com
* Version: 0
* This page shows the newest version of doc. To review and leave comments, please go to: [https://docs.google.com/document/d/1RxpapmSu5ZpXlpM8dtZTTzMHWVH2snDwjjeOa_3Nong/edit?usp=sharing](https://docs.google.com/document/d/1RxpapmSu5ZpXlpM8dtZTTzMHWVH2snDwjjeOa_3Nong/edit?usp=sharing)
* Reviewers: Vance, Qihui

# Overview
Telco network poses certain key challenges for a seamless cloud deployment as it involves multiple network functions from multiple vendors, all designed in their own form and shape, as each vendor tries to bring in their own differentiators.

Migration to the cloud also propagates adoption of open-source software and de-facto standards. In an open-source ecosystem, software that can’t adapt are less popular. Adaptability is as important as performance.

Also, in a mature Cloud-Native environment, PaaS layer would be owned by the Operator,
* PaaS stack is mostly made up of open-source software and CNCF helps certify a finite set of mature options.
* In the open-source community, standardisation is what the majority adopt. Any effort to standardise the PaaS stack and API’s would be counterproductive.
* PaaS is also productised and delivered to operators as an off the shelf solution. PaaS vendors are trying to fill the gaps left behind after putting together the open-source software. In this effort there is a fair chance they might introduce proprietary variations.
* PaaS usage SLA’s across operators might vary, impacting how much of PaaS services vendor applications can consume or rely on to deliver intended behavior and performance.

Cloud-Native platform needs to be segregated as,
* Telco PaaS: Focused on delivering Telco specific features, procedure and adaptations. Services in this layer interwork with Generic PaaS where necessary to deliver the end function. This layer can also be used for multi-tenancy to deliver application and vendor specific isolations and SLA’s.
* Generic PaaS: Implements generic cloud native functions using generally available software and tools.

One of the key objectives of Telco PaaS, together with Generic PaaS, is also to provide all the ‘platform’ needs of a Cloud-Natve telco workload. So the applications are lightweight and contain only code to deliver the intended business logic.

Telco PaaS management provides 3GPP and cloud-native compliant northbound and southbound interfaces for OSS, MANO and PaaS integrations. At the same time, it delivers a high level of reliability, agility and scale expected of distributed and cloud-native systems.

Focus of Telco PaaS is to implement functions necessary to support Telco workloads and procedures in a cloud native environment. It shall not duplicate the functions already available in the Generic PaaS layer/community rather interface, enhance or adapt Generic PaaS functions where available. As there are generally multiple options available in the Generic PaaS for any given function, interface and adaptations must follow plug-n-play approach to allow choices for the end-user and also ensure faster adaptations to newer and better options in the future. This is critical.

Telco PaaS management implements services, but not limited to, for Configuration Management, Fault Management, Log management, Performance Management, Topology management and High Availability for the managed NFs. There are opportunities to generalise certain other Telco specific functions such as subscriber tracing, Lawful Intercept (LI), CDR (Call Data Records), etc.

* Topology Management as a Service (TMaaS): This service models networks functions, components within each network function and associated resources as Managed Objects and makes it possible to manage the objects individually or as a group of related objects.
* Configuration Management as a Service (CMaaS): This service manages configuration of Network Functions and µServices. Configuration is described using Yang and encoded in JSON. NetConf and CLI are exposed for configuration management.
* Fault Management as a Service (FMaaS): This service implements 3GPP compliant fault and alarm management model. Provides interfaces for application µService to publish and subscribe to various events. It interfaces with the metrics management system (Prometheus) for TCA events. Exposed VES compliant NBI for notifications.
* Metrics Management as a Service (MMaaS): This service implements Prometheus at the core for metrics collection and monitoring and provides necessary correlations to 3GPP managed object model, events and clock aligned measurements.
* High Availability as a Service (HAaaS): Kubernetes does not meet fast HA requirements needed for certain Telco stateful services. HAaaS provides overlay HA capability by supporting a n:m Active-Standby model in a distributed scalable fashion.

# RELATED DOCUMENTS
## 3GPP SPECIFICATIONS
1. 3GPP TS 28.532: Management and orchestration; Generic management services
1. 3GPP TR 28.890: Management and orchestration; Study on integration of Open Network Automation Platform (ONAP) and 3GPP management for 5G networks
1. 3GPP TS 32.102: "Telecommunication management; Architecture"
1. 3GPP TS 32.300: "Telecommunication management; Configuration Management (CM); Name convention for Managed Objects"
1. 3GPP TS 32.352: Telecommunication management; Communication Surveillance (CS) Integration Reference Point (IRP); Information Service (IS)
1. 3GPP TS 28.533: Management and orchestration; Architecture framework
1. 3GPP TS 28.620: Telecommunication management; Fixed Mobile Convergence (FMC) Federated Network Information Model (FNIM) Umbrella Information Model (UIM) (V15.1.0)
## ETSI SPECIFICATIONS
1. ETSI GS NFV-SWA 001      	Network Functions Virtualisation (NFV); Virtual Network Functions Architecture
1. ITU SPECIFICATIONS
1. ITU-T Recommendation X.710 (1991): "Common Management Information Service Definition for CCITT Applications".
1. T-REC-X.731-199201-I!!PDF-E: State Management Function
## OTHER REFERENCES
1. VES:  https://wiki.onap.org/display/DW/5G+-+Real+Time+PM+and+High+Volume+Stream+Data+Collection  
1. VES: https://wiki.onap.org/display/DW/VES+7.1
1. Kubernetes: https://kubernetes.io/

# Requirements
Key requirements are,
* Telco PaaS shall implement functions necessary to support Telco workloads and procedures in a cloud native environment.
* Telco PaaS shall not duplicate the functions already available in the Generic PaaS layer/community rather interface, enhance or adapt Generic PaaS functions where available.
* As there are generally multiple options available in the Generic PaaS for any given function, interface and adaptations must follow plug-n-play approach to allow choices for the end-user and also ensure faster adaptations to newer and better options in the future. This is critical.
* Telco PaaS shall be deployable on any kubernetes based CaaS and Generic PaaS distributions that might be instrumented on Cloud or Bare metal.
* Telco PaaS shall support Telco standards compliant information and object models
* Telco PaaS shall support Telco standards compliant NBIs
  * NetConf for configuration management
  * VES for event notifications
  * NFV orchestration - Or-Vnfm-Em/Vnf???
* PaaS and CNF Packaging model and NFV alignment

# Architecture 
![](https://github.com/XGVela/XGVela/blob/master/figure/high-level-architecture-xgvela2.png)

## Existing Solution
Some of the functions for Telco-PaaS will be seeded from Mavenir MTCIL. For initial seeding, following functions are considered,
* Configuration Management as a Service (CMaaS)
* Topology Management as a Service (TMaaS)
* Fault Management as a Service (FMaaS)
* Core framework that includes the sidecar, CIM (CNF Interface Module). Discussed in the ‘Proposed Architecture’ section below.
* Helm based packaging framework

## Proposed Architecture - high level
![](https://github.com/XGVela/XGVela/blob/master/figure/high-level-architecture-telco-paas.png)

### CIM
CNF interface module, a component of Telco-PaaS, provides a single integration point API for Mavenir or 3rd party hosted applications.
* Deployed as a sidecar to application containers.
* Implements various single node design patterns to enable loose coupling of application containers to the infrastructure.
* Interfaces with application over REST for APIs and NATS for messaging and events.

### Telco-PaaS
* CMaaS exposes NetConf NBI for configuration and topology management. Interfaces with k8s for config discovery and push. JSON/REST interface to push config to application containers.
* TMaaS interfaces with k8s for auto-discovery of services, builds 3GPP NF models. Exposes REST and also interfaces with CMaaS to expose Topology data over NetConf.
* MMaaS is primarily Prometheus at the core.
* FMaaS interfaces with applications via CIM and with Prometheus for TCA. Enriches and exports events VES (version 7.1). Events can also be pushed via Kafka.


### Management Model
In a networked environment, the majority of the network functions, especially carrier class functions, comprise of many interrelated components that need to be individually managed by the management system.

For each function in the network, there are many different components that need to be discovered, monitored and managed by a management system. For the management system to manage a set of network functions, the network functions are represented or modelled as objects that can be stored in a database to monitor state and perform management operations.

All network functions are componentized, virtualised and grouped into CNF. Management system manages functions based on CNF view.

* Each NF is disaggregated into sub-services (micro-services for containerisation) of various types.
* One or more network functions can be deployed on Telco PaaS.
* Telco PaaS instance is deployed on General PaaS/CaaS and runs in its own namespace
* Each NF instance deployed on Telco PaaS runs in its own namespace.


Telco PaaS defines and implements a generic ManagedObject model schema for describing the exporting the cluster and NF topology. Topology will be rendered as a hierarchical structure of ManagedObjects. 

A ManagedObject models basic properties and relationships. These are updated with actual NF, µService resources (containers, pod, volumes, configuration, etc) properties and relationships upon discovery of the same via K8s APIs.

ManagedObject model is based on and in most part derived from 3GPP NRM (Release 16).

![](https://github.com/XGVela/XGVela/blob/master/figure/telco-paas-management-model.png)

Telco PaaS services are also managed as CNF’s. This is an obvious and available option as also discussed under NFV (NFV-IFA0-29).

> 7 Potential Architecture Enhancements
>
> 7.1 Architectural enhancement on PaaS related use cases
>
> 7.1.1 Overall NFC Architecture
>
> 7.1.1.1 General
>
> Potential architectural enhancements depend on the design options selected to model PaaS services and thus PaaS services management. Three main design options can be envisioned:
> * PaaS services are modelled as VNFs
> * PaaS services are modelled as a new type of NFVI resources
> * PaaS services are modelled as a new type of object specific to the PaaS layer

### State Management
A NF can assume a number of internal states to represent the status of the NF. Transitions between these states provide architectural patterns for some expected NF functionality. Before a NF can start its life cycle, it is a prerequisite that the NF was on-boarded (process of uploading NF package - charts, images, data etc.).

| **State** | **Description** |
| --- | --- |
| Null | A VNF Instance does not exist and is about to be created. |
| Instantiated Not Configured | VNF Instance does exist but is not configured for service. |
| Instantiated Configured - Inactive | A VNF Instance is configured for service. |
| Instantiated Configured - Active | A VNF Instance that participates in service. |
| Terminated | A VNF Instance has ceased to exist. |

Telco PaaS implements NFV states at NetworkFunction as well as NFService. States are correlated form k8s probes and resource events.

- Startup Probe
- Liveness Probe
- Readiness Probe
- POD events