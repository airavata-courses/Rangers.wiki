## Task accomplished

*  Deployment on JetStream open stack machines.
*  CI/CD using Jenkins (Master - slave configuration).
*  Consul.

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

