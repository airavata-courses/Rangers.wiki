# Load Balance testing on microservices using JMeter <br/>


We started with testing the load on the UI, then went on to our different microservices such as Notify and Room Service.
The throughput/second and error rate for UI for 3 replicas: <br/>
Request<t/>	Error rate<t/>	Throughput/minute <br/>
5000<t/>	 0.0<t/>	        11939.348 <br/>
7000<t/>	 0.0<t/>	        13821.245 <br/>
10000<t/>	 0.0<t/>	        20383.204 <br/>


##Output:
##UI for 3 replicas for 5000 users
![](https://github.com/airavata-courses/Rangers/blob/master/JMeter/ui5000.png)

##UI for 3 replicas for 7000 users
![](https://github.com/airavata-courses/Rangers/blob/master/JMeter/ui7000.png)

##UI for 3 replicas and 10000 users
![](https://github.com/airavata-courses/Rangers/blob/master/JMeter/ui10000.png)