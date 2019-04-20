## Task accomplished

*  Deployment on JetStream open stack machines.
*  CI/CD using Jenkins (Master - slave configuration).
*  Consul.

## Consul
Consul is a service mesh solution providing a full-featured control plane with service discovery, configuration, and segmentation functionality. The key features of Consul include Service Discovery, Health Checking, KV Store, Secure Service Communication, and Multi-Datacenter. Every node that provides services to Consul runs a Consul agent. The agents talk to one or more Consul servers. The Consul servers are where data is stored and replicated. The servers themselves elect a leader. 

### Consul usage in Rangers
* Consul servers are running on 5 different instances including the instances which have the 3 microservices i.e. User, Room and Notification on them, one for UI and one server which acts as the Consul Leader(149.165.157.130).
* We have eliminated the use of hard-coded API calls to the server by using Consul's discovery feature. A Generic API call which looks like this http://149.165.157.130:3000/login becomes http://userservice.service.consul:3000/login. This masks the IP addresses and is helpful when we are making multiple instances of the same service. We do not have to make any changes to the API call every time a new instance is added. Name resolution will be done in all the consul cluster members.
* All the service registration to consul agents are done automatically by the services (Python, Node JS and Java services) once it starts thus eliminating static configuration files.

For more information on Consul please visit https://www.consul.io/docs/index.html

### Deployment on JetStream open stack machines
* We have 5 ubuntu small VM images from jetstream.
* One instance for each micro service and one for UI and Jenkins master.
* 149.165.157.35 -- React server
* 149.165.156.196 -- Userservice
* 149.165.156.244 -- RoomService
* 149.165.156.112 -- NotificationService
* 149.165.157.130 -- Master

## CI/CD using Jenkins (Master - slave configuration).
* A master Jenkins is installed at 149.165.157.130
* There are 4 slaves located at :
  * 149.165.157.35 - Front end. 
  * 149.165.156.196 - user service. 
  * 149.165.156.244  - room service.
  * 149.165.156.112 - notification service. 
* When a git push is done, the master builds the code of the corresponding branch and deploys at corresponding slave machines.
* There are 4 jobs that listen to a GitHub web-hook message, the web-hook dictates the build process of jobs.

## Testing CI/CD
* Dummy commit on each branch.

## Consul 
* Consul master running on 149.165.157.130 (Rangers-5) start the consul server.
* All the microservices join this connection with the server.

### UI front - end branch
**Branch URL**: https://github.com/airavata-courses/Rangers/tree/UI

* http://149.165.157.35:3000/login

**Jenkins job**: http://149.165.157.130:8080/job/UI/

### Room microservice branch
**Branch URL**: https://github.com/airavata-courses/Rangers/tree/RoomService

**Jenkins job**: http://149.165.157.130:8080/job/RoomService/

### User microservice branch
**Branch URL**: https://github.com/airavata-courses/Rangers/tree/UserService

**Jenkins job**: http://149.165.157.130:8080/job/Userservice/

### Notification microservice branch
**Branch URL**: https://github.com/airavata-courses/Rangers/tree/NotificationService

**Jenkins job**: http://149.165.157.130:8080/job/notification/

