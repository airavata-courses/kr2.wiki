# Main Goals

1. Implement service discovery for the micro services
2. Integrate the messaging queue for the micro services
3. Implement CI/CD

# Tasks Done
1. Implemented the service discovery feature using Zoo Keeper.
2. Integrated the KAFKA messaging queue for the "JobInterest" of the user
3. Used Jenkins for CI/CD


You can access the [http://149.165.156.241:3000/](ReactUI-Client) here.

Use Cases to validate:

1. User Registration page : http://149.165.156.241:3000/profile
        User should be able to login successfully
2. User Profile : http://149.165.156.241:3000/details 
        Enter the registered email and user details will be displayed
3. User Job Search http://149.165.156.241:3000/
         Enter the job search details along with the mail ID
   Example : You have searched for job with email "ramya@gmail.com" 
4. Check the already searched jobs with email ID as input : http://149.165.156.241:3000/jobinterest
          When you enter "ramya@gmail.com" you should see the list of job items searched before.


       