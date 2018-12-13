## Introduction
Apache Airavata manages execution of computational scientific applications and workflows in grid-based systems, remote clusters and cloud-based systems. 
## High Level View of Airavata architecture

![](https://github.com/airavata-courses/kr2/blob/AiravataProfile/Overviewcolor.png)

Once an experiment is created, API server creates an experiments and stores it to be DB. Orchestrator server creates the process and tasks required for that experiment to be executed. These experiments are updated in RabbitMQ Queues along with their status. Helix manages to execute those tasks on super computer nodes to complete the process and updates the status of experiment.<br><br>




## Detailed View of Airavata architecture



![](https://github.com/airavata-courses/kr2/blob/AiravataProfile/ExperimentCreationColor.png)

Here, user submits the experiment, and the experiment with initially given details is stored to the
database and experiment ID is created.<br><br>

![](https://github.com/airavata-courses/kr2/blob/AiravataProfile/LaunchExperimentColor.png)

Using the experiment ID, the experiment is further updated with other execution details and 
updated to RabbitMQ for execution<br><br>

![](https://github.com/airavata-courses/kr2/blob/AiravataProfile/ExperimentProcessLifespanColor.png)

When the experiment is de-queued for execution, one process is created and this process is further divided 
into tasks and these tasks are further scheduled for execution through Helix. After the tasks are executed, the process status is updated which will further reflect in the experiment status<br><br>

## Components of Airavata architecture
1. API-Dev Server
2. Helix Server
3. Orchestrator
4. PHP Gateway Portal
5. RabbitMQ+Zookeeper
6. Registry
7. Database

## Tasks Accomplished
1. Understood the workflow execution of an experiment with each Airavata component.  
2. Added log lines in the code to analyze debug level logs.
3. Developed a tool in Python to profile each Airavata Component by parsing the INFO and DEBUG level logs.
4. Visualized the execution time of each component through pie charts.
5. Analyzed the results of profiling and deduced significant observations 

## Steps to run the profiling tool
1. git clone <repo_id>
2. git checkout AiravataProfile
3. cd kr2
4. python3 appParser_Assignment4.py

## Result Analysis

![](https://github.com/airavata-courses/kr2/blob/AiravataProfile/profile.png)
Airavata Profiler tool provides high level insight into the various components and their respective runtimes/execution time. Our tool is limited to profiling single experiment at a time. As of today, we have tested the tool on the api dev server against the orchestrator logs. Looking at the overall stats, it is evident that Helix is the major component contributing heavily towards the actual runtime of a single Gaussian experiment. We have used default allocation for submitting the gaussian experiment on the dev seagrid django portal. The default allocation includes  comet compute resource with 1 node count, 4 core count and 60 second wall time limit. 
The apiserver and orchestrator are deployed on a single jetstream instance while Helix is deployed on a different jetstream instance (gfac server).
It is not surprising to see that Helix takes the most time compared to Orchestrator and Apiserver, since Helix is the framework that actually maps the processes and tasks with compute resources and renders the results of the experiment launched.
The orchestrator is the most efficient component of the lot which is the heart of the Airavata architecture design. It uses RabbitMQ channels for asynchronous communication with other components like Zookeeper, Keycloak, Django portal, Experiment catalog (database) and Helix.
The apiserver receives the experiment inputs from the django portal and saves them to MariaDB database (app and experiment catalog). It also performs other duties like user permission checks with respect to compute resources, gateway permissions, storage preferences and permissions.

### API Server Component
This is the component using which the outside users/gateway developers can communicate with Airavata. Airavata API is developed using Apache Thrift. Airavata establishes a trust relationship with specific gateways and defers user-level authentication and authorization decisions to the gateway. 
Experiments are used to encapsulate information associated with a particular computational research experiment. Airavata API is responsible to create a skeletal experiment for a user and fill in the details through several update calls before launching the experiment

As depicted in the API Server Component Pie Chart, 
* UserPermissionChecks : Once an experiment is submitted, several code checks are executed to check whether the user is allowed to create the experiment, using user resource profile and group resource profile to validate permission and storage criterias. 
* SaveToDataBase: Using the details submitted by the user, an experiment object is created and saved to the experiment Catalog
* ExperimentCreation: An experiment entity will be created along with the gateway  experiment description, user name, project details and also persists these details.
* ApiServerLaunch:  Once the experiment entity is created, the experiment status change will be published to RabbitMQ status publisher and Using the experiment ID of the created experiment, it will be then submitted to the gateway for execution using the RabbitMQ experiment queue.

### Orchestrator Component

The orchestrator heart of the airavata architecture design, is the quickest component among the other three components.The Orchestrator’s role is to translate gateway-provided Experiment descriptions into specific Tasks. The gateway may fully specify the Experiment and its qualities of service.  If these are absent, however, the Orchestrator may supply these values.The Orchestrator may interact with a resource or associated information services to determine the current state of the resource.  States could include “down”, “busy”, “ok”, etc.

With the available debug logs from orchestrator, we found that it uses RabbitMQ for asynchronous communication with other components such as Registry, Keycloak and also check the state of the experiment result.The Orchestrator holds a Task until the Resource it needs is available.It also holds many tasks rather than submitting them all at once to a Resource’s queuing system. Many resources limit the number of jobs that they allow in their queuing system or have other policies that may make it useful to avoid immediate submission. Orchestrator also periodically checks registry find orphaned tasks and associate them with new helix instances.We did not profile multiple experiments at the same due to time constraints.
   
### Helix Component
Helix executes the tasks on the supercomputer nodes such as TACC and IU supercomputers. The mapping of processes and tasks is essentially done by the Orchestrator which groups all the tasks under a process and creates a DAG(Directed Acyclic Graph) of tasks representing the sequence in which the tasks would be executed and saves it to the Database. Helix Controller fetches this DAG from the database and executes it on the super computers according to the sequence.
There are three tasks associated with the process namely: Configuring Workspace , Input Data Staging and Output Data Staging. Out of these three tasks, we found that Output Data Staging had a larger execution time and had a major share in contributing to the overall execution time of the Helix component.    
   
## Depolyment

We followed the installation steps mentioned in the documentation for deploying Airavata components on Jetstream. Although we faced many issues while running the ansible scripts for each component , we successfully managed to complete the deployment. However, there is still some issue in accessing the PGA portal through which users can create and launch experiments. We posted our issue on the dev mailing list but haven't received any help yet. Due to time constraints, we decided to focus on getting our tool ready instead of spending time in solving the issue.

