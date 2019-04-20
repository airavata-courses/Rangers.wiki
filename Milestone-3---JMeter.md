# Load Balance testing on microservices using JMeter <br/>


We started with testing the load on the UI, then went on to our different microservices such as Notify and Room Service.
The throughput/second and error rate for UI for 3 replicas: <br/>
Request	Error rate	Throughput/minute
5000	 0.0	        11939.348
7000	 0.0	        13821.245
10000	 0.0	        20383.204


##Output:
##UI for 3 replicas for 5000 users
![](https://github.com/airavata-courses/Rangers/blob/master/JMeter/ui5000.png)

##UI for 3 replicas for 7000 users
![](https://github.com/airavata-courses/Rangers/blob/master/JMeter/ui7000.png)

##UI for 3 replicas and 10000 users
![](https://github.com/airavata-courses/Rangers/blob/master/JMeter/ui10000.png)