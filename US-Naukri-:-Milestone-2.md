# Main Goals

1. Implement service discovery for the micro services
2. Integrate the messaging queue for the micro services
3. Implement CI/CD

# Tasks Done
1. Implemented the service discovery feature using Zoo Keeper.
2. Integrated the KAFKA messaging queue for the "JobInterest" of the user
3. Used Jenkins for CI/CD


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

5. Jenkins is running on http://149.165.170.124:8080. There are 4 jenkin pipelines designed catering to each microservice. Each pipeline has a Build , Test and Deploy stage. Build includes steps installing the dependencies, Test stage running test cases and Deploy has steps to deploy to the respective microservice instance. Deploying is done in the post stage only when the Build and test stages have passed successful. We will mail the jenkins credentials if required. 
       