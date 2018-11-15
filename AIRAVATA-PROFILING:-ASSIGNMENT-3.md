![](https://github.com/airavata-courses/kr2/blob/AiravataProfile/AIRAVATA%20PROFILING.png)

Diagram:
When the scientist submits an experiment through the front end:
1. API server creates an experiments and stores it to be DB.
2. Orchestrator server creates the process and tasks required for that experiment to be executed
3. These experiments are updated in RabbitMQ Queues along with their status.
4. Helix manages to execute those tasks on super computer nodes to complete the process and updates the status of experiment.

We have collected the logs from step 1 to step 3 and analyzed them to depict the execution time with respect to each components.



Goal: Analyze the AIRAVATA components and its response time.

Tasks Accomplished:
1. Executed simple experiment on AIRAVAT_DEV server by submitting Gaussian file 
2. Collected the logs with both INFO level and DEBUG level (Java log4j logging system)
3. Analyzed the logs with respect to component control flow for one experiment execution and also time taken for each component.
4. Depicted the time taken for each component using the python PIE chart.