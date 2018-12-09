# Introduction
Apache Airavata manages execution of computational scientific applications and workflows in grid-based systems, remote clusters and cloud-based systems. 
# High Level View of Airavata architecture

![](https://github.com/airavata-courses/kr2/blob/AiravataProfile/AIRAVATA%20PROFILING.png)
# Detailed View of Airavata architecture

![](https://github.com/airavata-courses/kr2/blob/AiravataProfile/ExperimentCreation.png)

![](https://github.com/airavata-courses/kr2/blob/AiravataProfile/LaunchExperiment.png)

![](https://github.com/airavata-courses/kr2/blob/AiravataProfile/ExperimentProcessLifespan.png)

# Components of Airavata architecture
1. API-Dev Server
2. Helix Server
3. Orchestrator
4. PHP Gateway Portal
5. RabbitMQ+Zookeeper
6. Registry
7. Database

# Tasks Accomplished

# Result Analysis

Airavata Profiler tool provides high level insight into the various components and their respective runtimes/execution time. Our tool is limited to profiling single experiment at a time. As of today, we have tested the tool on the api dev server against the orchestrator logs. Looking at the overall stats, it is evident that Helix is the major component contributing heavily towards the actual runtime of a single Gaussian experiment. We have used default allocation for submitting the gaussian experiment on the dev seagrid django portal. The default allocation includes  comet compute resource with 1 node count, 4 core count and 60 second wall time limit. 
The apiserver and orchestrator are deployed on a single jetstream instance while Helix is deployed on a different jetstream instance (gfac server).
It is not surprising to see that Helix takes the most time compared to Orchestrator and Apiserver, since Helix is the framework that actually maps the processes and tasks with compute resources and renders the results of the experiment launched.
The orchestrator is the most efficient component of the lot which is the heart of the Airavata architecture design. It uses RabbitMQ channels for asynchronous communication with other components like Zookeeper, Keycloak, Django portal, Experiment catalog (database) and Helix.
The apiserver receives the experiment inputs from the django portal and saves them to MariaDB database (app and experiment catalog). It also performs other duties like user permission checks with respect to compute resources, gateway permissions, storage preferences and permissions.   

