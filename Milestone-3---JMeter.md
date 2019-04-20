Load Balance testing on microservices using JMeter
We started with testing the load on the UI, then went on to our different microservices such as Notify and Room Service.
The throughput/second and error rate for UI for 3 replicas:
Request	Error rate	Throughput/minute
5000	0.0	11939.348
7000	0.0	13821.245
10000	0.0	20383.204


Output:
UI for 3 replicas for 5000 users
 
UI for 3 replicas for 7000 users

 

UI for 3 replicas and 10000 users

 ![](C:\Users\rohan\Desktop\images\ui5000.png)


The throughput/second and error rate for Room microservice for 3 replicas:
/rooms or /viewListings
Request	Error rate	Throughput/second
5000	32.54%	201.6
7000	33.46%	248.9
10000	32.9%	336.6

 

 

 


The throughput/second and error rate for Email Notification for 3 replicas:

/notify 
Request	Error rate	Throughput/second
500	79.80%	5.7
1000	80.46%	2.5

 

 

We have observed that our UI gives a large throughput, however, our other microservices do not.
Microservice Capacity: 

Microservice	Capacity
UI	17000
Rooms	10000
Notify	300

To improve throughput, we can increase the replicas

