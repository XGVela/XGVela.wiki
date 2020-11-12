# Tracking

## Author(s):


Name
Email
Date
Azhar Sayeed
asayeed@redhat.com
11/9/2020



Original File as google share - https://drive.google.com/file/d/1IvcMtxbGXmqjwCvmsnKRi-PR30nbUpwo/view?usp=sharing



Version:
0.5

# High Availability

## Overview
This document describes the high availability architecture, models and requirements for Telco’s consumption of xGVela. The requirements and architectures described in this document apply to general PaaS and xGVela components alike. Some of these requirements can be achieved through the tuning/deployment models of the platform and others can be achieved via the orchestration or workloads. 

These requirements have been identified as MUST, SHOULD and SHALL to show mandatory, expected and optional behavior

Telcos deploy a cloud environment at the far edge, edge including regional locations and the core data centers. The availability requirements differ at each location. While high availability of the platform is a MUST HAVE requirement at the core data center, it may be a SHALL HAVE requirement as you move towards the far edge site with in the Telco infrastructure. Capturing high availability requirements for all the use cases and deployment models is a tall order and requires a full workstream in Telco infrastructure design.

The goal of this document is not to revisit the deployment models or define high availability for all the model but to highlight additional asks for Telco specific use cases and deployments

## High Availability for Telco Networks 

High availability is needed to ensure service availability and continuity. Enabling mechanisms are distributed throughout the system, at all levels, and the redundancy of the hardware and software subsystems eliminate single points of failure (SPOFs) that can affect the service. Control mechanisms for these redundant components are distributed to associated control and redundancy management systems. The control processes should be implemented at the lowest level that has sufficient scope to deal with the underlying failure scenarios, with escalation to higher-level mechanisms when failure cannot be handled at lower levels. This ensures that the fastest mechanisms are always used, as the remediation control loop times generally increase when the decision logic is moved up in the stack or into broader control domains.

High availability alone is not sufficient for telco services. In addition to high availability of the service, service continuity after failures and failovers is also required. Service continuity requires associated state protection mechanisms to be implemented for the stateful components, e.g. using state checkpointing. State protection mechanisms are the responsibility of the associated state “owner” processes, whether they are part of the infrastructure or part of an application. In other words, SDN controllers would be responsible for their internal state protection, while applications implemented as network functions would be responsible for their internal state.

For the redundancy, the target is to decrease the amount of redundant resources required. This implies that the direction of the redundancy structures is away from dual-redundant (typically active-standby 1:1 prevalent in the “box” implementations) towards either N+1 or N:1 schemes. This is enabled by the reduction or elimination of the direct physical attachment associations with the use of the cloud native functions, a move towards micro-services types of architectures, and the ability to add, remove and relocate service instances dynamically, based on offered load and resource utilization state. The infrastructure support for such mechanisms is essential for success, and the new, more dynamic configuration of the applications and services has many implications for both network services as well as the whole control, orchestration and assurance software stack.   

The availability and continuity mechanisms use “intent”-driven interfaces. The intent specifies the desired state, connectivity or other aspect of the system from the service user’s perspective. The orchestration and control systems determine the implementation of the request, using the network resources available at the time of new request, and subsequently ensure that the intent continues to be met while the service is in use. 

The associated orchestration and control subsystems are always aware of both the intended configuration and the actual configuration, and can autonomously work to drive the system to intended state should there be deviations (either due to failures or due to intent changes). 

## Network Topology HA Considerations

HA mechanisms associated with Network topology are out of scope of this document.

# Architecture 

In the access network, redundancy mechanisms are more technology-specific, and also vary by the market or application. For example, redundancy and access connection redundancy are typically not supported for residential customers due to extra cost, while for large and critical business locations, redundancy may be supported all the way to the customer premises. Redundancy mechanisms need to be investigated in the context of the specific access technology, especially for mechanisms at the level of the subscriber interface. While topics like Network redundancy and HA are out of scope of this document, it is expected that Telcos will design the PaaS to be implemented with multiple network interfaces, hardware and software redundancies to be full HA.


## Deployment Models of PaaS.

xGVela PaaS can be deployed in the core DC, regional DC, in the central office, Metro or regional POPs, In building centers and far edge sites such as cell site aggregation locations, enterprise CPE, ruggedized IoT gateways etc. These are multiple nodes at core or regional locations to single nodes in far edge situations.
Refer to picture below

# Requirements
Telco infrastructure can be divided into three categories for availability of the infrastructure. They are:

No HA: For the infrastructure components – the high availability for services and applications can be achieved through stateful applications that can reconnect to different upstream or downstream devices and applications in case of failure. However, upon failure of the device, the application or the microservice running in that environment is shut down and no service is available from that instance of the application
Partial HA: In this context there is high availability of the platform but limited to some failure scenarios such as single failure or double failure where the infrastructure can continue to operate but in a degraded environment
Full HA: The infrastructure operating the cloud environment is operating in full HA mode where upon failure of any server hardware component or software component is full capable of continued operations as if nothing happened. 

With the above scenarios following are the overall requirements for xGVela PaaS on HA

The PaaS SHALL be capable of being deployed in any footprint – VM or bare metal and HA is equally applicable to both models
The PaaS MUST support quorum-based redundancy models for controllers. This implies there are n>=3 controllers where n is odd such that (n/2)+1 controllers are required to be operational for full quorum
The PaaS SHALL support Active-Standby redundancy model for cluster controllers. If a quorum-based model is not supported then the cluster shall support an active standby controller model at a minimum. Active-Standby implies one controller is active while another one is on hot or cold standby and can take over operations upon detection of failure or via manual intervention.
Active-Standby model can be a 1+1 or N+M where N and M >= 1. This model while complex in implementation is well known and understood by Telcos in which N active controllers are backed up by M standby controllers
The PaaS MUST allow deployment of stateful and stateless applications. The HA of the cluster MUST allow for deployment of all types of applications and MUST NOT restrict any application types due to sharing of resources such as registry, databases etc.
The PaaS MUST be capable of upgrades – see more details below on each operational environment requirements
The PaaS MUST accomplish graceful shutdown during degraded environment operations



### Non HA Operational environment for PaaS

This operational environment is a PaaS or its components deployed in a single nodes or a server in a remote location such as far edge. If the server/device fails there is no service – because there are no redundant servers. If it is a single node deployed then the PaaS is operating in a non-redundant environment and is prone to hardware or software failure. In such deployment models, Application HA may be accomplished where applications and network functions are lighted up across multiple single nodes and communicate with each other via a heartbeat function to detect failures or connect with each other upstream or downstream nodes and are activated either automatically or via orchestration during such failure scenarios. 

### Partial HA

Partial HA can be defined as high availability under limited failures. In this scenario, the system is designed for optimal costs with minimum components to meet the basic HA requirements. So, under single failure or limited failures the PaaS continues to operate with no degradation in service. Once the threshold is crossed with respect to failure scenarios the PaaS goes into graceful shutdown mode or read only mode of operation

Let us examine the above scenario with an example. For example, a single node is deployed either as part of a distributed cluster or as a remotely managed device. In such scenarios this single node is hosting network functions or applications that operate normally. If the connectivity is lost between this single node and its control plane or management plane but the data path exists for user traffic to flow, then this is a limited failure scenario where the node has lost partial connectivity to the control plane but is otherwise functional. In such scenarios the workloads can continue to function. Following are the requirements that must be supported by the PaaSin such scenarios.

The compute node MUST continue to be operational and the PaaS MUST continue to provide service to the applications and network functions when connectivity is lost to the PaaS control plane
The compute node when reconnected back with the control plan MUST NOT evacuate the workloads. The control plane may mark the node tainted or stale until it can authenticate the node and verify the workloads running and then decide based on policy if the nodes needs to be reset or refreshed
If the node reboots while disconnected from the control plane then the node MUST NOT operate or attempt to bring up the workloads as the node is no longer authenticated and is NOT operating under an environment of trust. This scenario is considered as a double or multiple failure and partial HA covers limited failures only.


### Full HA

Full HA is defined as the PaaS is operational in a highly available environment. These systems are designed with lots of redundancy in hardware and software components. The PaaS controllers operate in N+M or quorum mode where it can tolerate (n/2)-1, n>=3 node failures and still be fully functional. The system would be designed in such a way that node, link and application failures are tolerated including multiple failures. Full HA designs are more costly and at the discretion of the user or Telco. The amount of redundancy varies from deployment to deployment based on cost and operational comfort.

In full HA mode, multiple nodes are deployed with control plane and enough compute power to run applications in redundant modes such as replica sets. Traffic and sessions are automatically load balanced across replica instances based on defined policy. Following are the requirements for full HA

PaaS MUST continue to operate under multiple node/server failures until quorum is maintained. See next requirement.
When controller quorum is lost, PaaS MUST operate in read only mode where applications that are running must remain up. No new applications can be scheduled in this mode of operation. This controller quorum is applicable to any control plane functions be it SDN, Infrastructure or other application controllers. The choice of deploying custom controllers in kubernetes is dependent on the application and the deployment model and replica sets for those custom controllers are defined as part kubernetes deployment

## Reporting Requirements

Following are the reporting requirements wrt to changes in HA operating scenarios

## Service chaining for HA

# Existing Solution
Most of the existing PaaS platforms today have an HA model 
Underlying PaaS vs xGVela - distinction in functionality


# Proposed Architecture - high level

## Pros and Cons 
of the proposed approach

## Gaps 

List the gaps in the current architecture
Analysis of where these gaps can be addressed

# Summary
