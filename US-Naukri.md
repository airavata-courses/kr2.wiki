# Description
Engineer a job portal system that allows job seekers in the United States of America to efficiently search open positions with minimal time and effort.

# Technologies
* Microservices: 
    1. Flask 
    2. NodeJS
    3. Go Lang

* DB - MongoDB
* Front end - React 
* Apache Thrift


# User Stories
* Allow users to register with our system
* Users must be able to view open positions available in the US
* Recommend jobs based on the “Visa status”, location etc

# Value Proposition
* Designing and developing an efficient and scalable application using microservices architecture
* Understanding and applying DevOps principles with the help of suitable tools
* Experience the fun of implementing one-click deployments

# Napkin diagram
![Napkin Diagram for US-Naukri job portal](https://github.com/airavata-courses/kr2/blob/master/napkin-diag.jpg)

# Architecture diagram
![Architecture Diagram for US-Naukri job portal](https://github.com/airavata-courses/kr2/blob/master/architecture.png)

# Microservices

Presently we have three microservices:
* User Profile - This microservice is built in Node.js . It will take the users details entered in the registration form and store in the database. It will also fetch data of the user to be displayed on the User profile page. User has to enter their registered email address to access their profile page. We plan to add the login feature in the next assignment.

* Job Search - This microservice is built in Flask. The search filters entered on the Job Search page will be passed to the Flask microservice which will call the Github Jobs API and fetch the jobs based on the search parameters.

* Job Reccomendation - This microservice is built in Go lang and aims to recommend jobs based on the user preferences or search history of the user. It is currently not yet functional but we plan to implement it fully before the next assignment deadline.

The front end of the application is implemented in React. All these microservices are present on separate branches and integrated with Travis CI which runs builds when a commit is pushed to these branches. 

# Starting the application
  Pre -Requisites <br\>
    Ansible should be installed <br\>. 
    Installing ansible using PPA: 
      * sudo apt-add-repository ppa:ansible/ansible
      * sudo apt-get update
      * sudo apt-get install ansible 

Please follow the steps to start the project on Linux
  * Clone our repo: git clone https://github.com/airavata-courses/kr2.git
  * cd kr2
  * Install ansible if not present 'sudo apt install ansible'
      
  * Checkout to CI/CD branch : git checkout CI/CD
  * Run the ansible scripts:
       * ansible-playbook ansible-Linux.yml --connection=local --ask-become-pass

 If you facing issues running the ansible script or using any other platform, please follow the following steps:
   ## Starting React server 
    Pre-Requisites 
    1) Node Installation  
        Mac : $ brew install node 
                 More Details: http://blog.teamtreehouse.com/install-node-js-npm-mac 
        Linux: $ curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -  
                $ sudo apt-get install -y nodejs 
                More Details: https://nodesource.com/blog/installing-node-js-tutorial-ubuntu/

    2) Install the React Application Tool: 
        Linux: $ sudo npm install -g create-react-app 
        Mac: $ npm install -g create-react-app
 
    Steps 
        1) git clone https://github.com/airavata-courses/kr2.git
        2) cd kr2 
        3) Checkout to ReactUI branch : git checkout ReactUI
        4) cd userinterface
        5) $ npm install
        6) $ npm start
    Access the application at http://localhost:3000/
    
   ## Starting Node server (User Profile Microservice)





   

   