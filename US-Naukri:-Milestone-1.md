# Description
Engineer a job portal system that allows job seekers in the United States of America to efficiently search open positions with minimal time and effort.

# Technologies
* Microservices: 
    1. Flask 
    2. NodeJS
    3. Go Lang

* DB - MongoDB
* Front end - React 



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

## Starting application using Ansible
    Pre -Requisites
     1) Ansible should be installed- 
           Installing ansible using PPA: 
             * sudo apt-add-repository ppa:ansible/ansible
             * sudo apt-get update
             * sudo apt-get install ansible
     2) Python3-
           If python3 not already installed, please install it:
             * Mac : $ brew install python3
             * Linux: follow steps to install python3 at https://docs.python-guide.org/starting/install3/linux/
     3) Curl 
     4) Python 2.7 
     5) pip2
 
    Please follow the steps to start the project on Linux
           * Clone our repo: git clone https://github.com/airavata-courses/kr2.git
           * cd kr2     
           * Checkout to CI/CD branch : git checkout CI/CD
           * Run the ansible script:
                 ansible-playbook ansible-Linux.yml --connection=local --ask-become-pass

    If any of the microservice is down, it must be ports issue due to the port being already in use.
           * For JobRecommendation_Go service - $ kill -9 $(lsof -t -i:3050)
           * For JobSearch_Flask service - $ kill -9 $(lsof -t -i:5000)
           * For ReactUI service - $ kill -9 $(lsof -t -i:3000)

 If you facing issues running the ansible script or using any other platform, please follow the below steps to install microservices manually
   ## Starting Go-Gin Micro service (Job Recommendation)
    Pre-Requisites
      Docker installation
       Mac : $ Follow instruction at https://docs.docker.com/docker-for-mac/install/ 
       
       Linux : Clone repo and execute $ cd kr2 
               $ git checkout JobRec_Go
               $ ./installDocker.sh  (verified for Ubuntu 16.04)
       For Ubuntu 18.04:
             follow steps to install docker at https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04 

     Clone repo and execute $ cd kr2
     Checkout to branch JobRec_Go: $ git checkout JobRec_Go    

    1) Build docker image
       Mac/Linux : $ docker -t jobrec .
   
    2) Run the docker image
       Mac/Linux : $ docker run -p 3050:3050 -it jobrec &
    
    3) Verify Go service is up
        Mac/Linux : $ ps -ef | grep 3050

 ## Starting Python-Flask Micro service (Job Search)
    Pre-Requisites
       Python3
       If python3 not already installed, please install it
       Mac : $ brew install python3
       Linux : follow steps to install python3 at https://docs.python-guide.org/starting/install3/linux/

    Clone Repo and execute $ cd kr2
    Checkout to branch JobSearch_Flask: $ git checkout JobSearch_Flask

    1) Install python and flask dependencies
       Mac/Linux : $ pip3 install -r requirements.txt

    2) Start the flask server
       Mac/Linux : $ python3 server.py &  

## Starting Node server (User Profile Microservice)
     
     Pre-Requisites

      1) Node Installation- 
       Mac : $ brew install node 
       More Details: http://blog.teamtreehouse.com/install-node-js-npm-mac

       Linux: $ curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash - 
              $ sudo apt-get install -y nodejs
       More Details: https://nodesource.com/blog/installing-node-js-tutorial-ubuntu/

       Steps to run the UserProfile micro service

       1) $ git clone "https://github.com/airavata-courses/kr2.git"

       2) $ cd kr2

       3) $ git checkout NodeMongo

       4) Install the node_modules dependencies
          $ npm install

       5)Execute the application 
          $ node index.js
 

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
    
   





   

   