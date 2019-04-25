## Milestone 4 tasks 
* Deployed all services across IU and TACC
* Used HAProxy and Nginx reverse proxy on IU and TACC
* Setup blue-green deployment on Kubernetes for IU and TACC
* Setup CI/CD to build and deploy blue-green branches for each microservice
* No blue-green branches for the microservice which accesses the local database 
* OpenID Connect for Authentication

## Detailed Information
### OpenID Connect
* We have used OpenID connect for authentication. To fulfill the requirement we used react-google-login.

### Setup HAProxy and Nginx reverse proxy on IU and TACC
* Each HAProxy is connected to both IU and TACC networks which ensures that when any one of the data centers goes down, it redirects the traffic to the other data center. 

*We can check the statistics of HAProxy using the following URL:

**IU:** http://149.165.156.200/haproxy?stats

**TACC:** http://129.114.16.217/haproxy?stats

We used Nginx to internally map all our microservices which helps to eliminate the need to hard-code IP addresses and port numbers and make the code uniform across IU and TACC networks.

### Setup Blue-Green deployment on Kubernetes for IU and TACC
Each microservice has its own Blue deployment and Green deployment yaml file. Our Kubernetes cluster consists of 6 pods for each microservice i.e. 3 green pods and 3 blue pods. We have a different blue and green branch for each microservice so that one branch is always 1 commit ahead of the other. This would ensure that if the new commit has an issue or runs into an error then we can quickly switch the traffic to the other deployment.
We also have different docker files for each microservice (blue and green). 

### Setup CI/CD to build and deploy Blue, Green branches for each microservice


## Steps to run the Project
* UI can be accessed on
http://js-156-200.jetstream-cloud.org/ <br/>

* Jenkins Server: <br/>
http://149.165.157.130:8080/login?from=%2F

## Challenges faced
* **Blue-Green Deployment:** After doing initial research, we figured out multiple ways to implement Blue-Green deployment. Figuring out the best way for our architecture and application was a challenge.
* **OpenID Connect:** 
* Figuring out a way to not hard-code IP addresses and port numbers on IU and TACC - We used Nginx to solve the problem.