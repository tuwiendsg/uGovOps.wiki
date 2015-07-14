The uGovOps is a runtime framework for dynamic, on-demand governance of elastic IoT cloud systems under uncertainty.Generally, uGovOps provides a policy language and runtime mechanisms to enable developing and executing *Governance Strategies* in IoT cloud systems under presence of uncertainty.
This repository contains the current implementation of uGovOps prototype. The main parts of the uGovOps framework are:
* [The uGovOps controllers](#controller)
* [The uGovOps agents](#agents)

Additionally, this repository contains a [_virtualized testbed_](https://github.com/tuwiendsg/uGovOps/tree/master/Testbed-setup) (based on Docker containers) for software-defined IoT cloud systems and several [_demo applications_](https://github.com/tuwiendsg/uGovOps/tree/master/Demo-applications).

### <a name="controller"></a> The uGovOps controllers

The uGovOps controller represents a central
point of interaction with all available governance capabilities.
It provides a mediation layer that enables users
to interact with software-defined IoT cloud systems in a conceptually centralized
fashion, without explicitly worrying about the underlying IoT gateways or other IoT devices.

Internally, the governance controller
comprises several cloud-based microservices. These are independently deployable services that expose REST APIs.
These services are mainly implemented in Java and Scala programming languages and they rely on proven 
technologies such as Spring Boot (Actuator) to define and manage exposed APIs. These APIs are used by the operational governance processes, e.g., to invoke a governance capabilit, and by the IoT gateways, e.g., to obtain a new capability. Most important services
include:[DeploymentManager and ProfileManager](/tuwiendsg/uGovOps/tree/master/GovController/manager),
[APIManager and GovernanceScopeCoordinator](/tuwiendsg/uGovOps/tree/master/GovController/apimanager) as well as the [ImageBuilder](/tuwiendsg/uGovOps/tree/master/GovController/builder) and the [DependencyManager](/tuwiendsg/uGovOps/tree/master/GovController/dms).

### <a name="agents"></a> The uGovOps agents

The [uGovOps agents](/tuwiendsg/uGovOps/tree/master/uGovOps-agents) run inside IoT gateways. Generally, they support the controller to deploy, execute/invoke and manage the available governance capabilities. Since these gateways usually have constrained resources such as available memory and computing power, the agents are implemented as a light-weight Shell scripts. The ProvisioningAgent and the Profiler are realized as stand alone components with a well-defined lifecycle. Currently they are periodically executed by the OS or Linux Userland (e.g., BusyBox) as Cron Jobs and they mostly perform the tasks issued by the controller, inside the devices. Additionally, uGovOps provides a GovernanceAgent. It comprises a generic part (a.k.a the Mapper) and a preinstalled governance capabilities such as the Capabiltiy Manager (cManager). The Mapper is implemented as an extension to a light-weight httpd server and its main responsibility is to dispatch the incoming requests(invocations) to the capabilities. 