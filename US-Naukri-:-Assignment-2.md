![Architecture of micro-service with ZooKeeper, Kafka and Jenkins](https://github.com/airavata-courses/kr2/blob/master/USNaukri.png)


# Main Goals

1. Implement service discovery for the micro services
2. Integrate asynchronous communication between the micro services
3. Implement CI/CD

# Tasks Done
1. Implemented the service discovery feature using Zoo Keeper.
2. Integrated the KAFKA messaging queue for the "JobInterest" of the user
3. Used Jenkins for CI/CD


# Service Discovery
We are using Zookeeper to register and discover the micro-services. Self registration pattern is used where in each microservice will register itself by adding it's own instance's IP address in Zookeeper node. When the Client application is instantiated, it will get the URI of each micro-service along with the port from Zookeeper to identify the IP address of the instance at which the micro-service is running.

# Asynchronous Communication
We are using Kafka to implement asynchronous communication. Our present use case of kafka is to store the job interests of the user which he has searched.
The Producer will send the user job interest (job description) to the kafka and when the user wants to see his job search details which he has searched for, the consumer will fetch from kafka and update it on the list with email id he has used to search the job. 

# Continuous Integration and Deployment
There are 5 ( 3 microservices , 1 dev  and 1 React UI) instances running on jetstream using the openstack API.
Jenkins is running on the dev instance at http://149.165.170.124:8080. There are 4 pipelines designed catering to each microservice. Each pipeline has a Build , Test and Deploy stage. Build includes steps installing the dependencies, Test has steps to run defined test cases and Deploy has steps to deploy to the remote instance where microservice has to run. Deploying is done in the post stage only when the Build and test stages have passed successful. 
As soon as any changes are pushed to a microservice branch in Github, it's associated pipeline is triggered in Jenkins where it is build and tested on the dev instance and deployed to the microservice's prod instance. This is how we achieve Continuous Integration and Deployment.
The 4 pipelines in Jenkins are  namely JobSearchFlask , NodeMongo, SpringBoot , ReactUI.
We will mail the credentials for Jenkins  if required. 

# Accessing Application and Uses Cases to Validate
You can access the application http://149.165.156.241:3000/ here.

Use Cases to validate:

1. User Registration page : http://149.165.156.241:3000/profile
        User should be able to login successfully
2. User Profile : http://149.165.156.241:3000/details 
        Enter the registered email and user details will be displayed
3. User Job Search http://149.165.156.241:3000/
         Enter the job search details along with the mail ID . 
   Example : You have searched for job with email "ramya@gmail.com"
   We are using the Github Jobs API which may not have an extensive search base to search jobs from. There might be instances where search doesn't return any results for the specified filters. The filters according to us which provide validated results are - 1) Keyword : Python , Location : Chicago , Title: Software Developer, Limit to Full Time: Yes
                                      2) Keyword : Python , Location :  ,Title: , Limit to Full Time: Yes
                                      3) Keyword : Node.js , Location : New York ,Title: Software Developer , Limit to Full Time: Yes  
4. Check the already searched jobs with email ID as input : http://149.165.156.241:3000/jobinterest
          When you enter "ramya@gmail.com" you should see the list of job items searched before.


       