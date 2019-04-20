# Load Balance testing on microservices using JMeter <br/>


We started with testing the load on the UI, then went on to our different microservices such as Notify and Room Service. <br/>
## The throughput/second and error rate for UI for 3 replicas: <br/>
<table>
<tr> <td>Request</td>	<td>Error rate</td>	<td>Throughput/minute </td></tr>
<tr> <td>5000</td>	<td>0.0</td>	        <td>11939.348 </td></tr>
<tr> <td>7000</td>	<td>0.0</td>	        <td>13821.245 </td></tr>
<tr> <td>10000</td>	<td>0.0</td>	        <td>20383.204 </td></tr>
</table>


## Output: <br/>
### UI for 3 replicas for 5000 users <br/>
![](https://github.com/airavata-courses/Rangers/blob/master/JMeter/ui5000.png) <br/>

### UI for 3 replicas for 7000 users <br/>
![](https://github.com/airavata-courses/Rangers/blob/master/JMeter/ui7000.png) <br/>

### UI for 3 replicas and 10000 users <br/>
![](https://github.com/airavata-courses/Rangers/blob/master/JMeter/ui10000.png) <br/><br/>

## The throughput/second and error rate for Room microservice for 3 replicas: <br/>
<table>
<tr> <td>Request</td>	<td>Error rate</td>	<td>Throughput/minute </td></tr>
<tr> <td>5000</td>	<td>32.54%</td>	        <td>201.6 </td></tr>
<tr> <td>7000</td>	<td>33.46%</td>	        <td>248.9 </td></tr>
<tr> <td>10000</td>	<td>32.9%</td>	        <td>336.6 </td></tr>
</table>


## Output: <br/>
### Room microservice for 3 replicas for 5000 users <br/>
![](https://github.com/airavata-courses/Rangers/blob/master/JMeter/rooms5000.png) <br/>

### Room microservice for 3 replicas for 7000 users <br/>
![](https://github.com/airavata-courses/Rangers/blob/master/JMeter/rooms7000.png) <br/>

### Room microservice for 3 replicas and 10000 users <br/>
![](https://github.com/airavata-courses/Rangers/blob/master/JMeter/rooms10000.png) <br/><br/>

## The throughput/second and error rate for Email Notification for 3 replicas: <br/>
<table>
<tr> <td>Request</td>	<td>Error rate</td>	<td>Throughput/minute </td></tr>
<tr> <td>500</td>	<td>79.80%</td>	        <td>5.7</td></tr>
<tr> <td>1000</td>	<td>80.46%</td>	        <td>2.5</td></tr>
</table>


## Output: <br/>
### Email Notification for 3 replicas for 500 users <br/>
![](https://github.com/airavata-courses/Rangers/blob/master/JMeter/email500.png) <br/>

### Email Notification for 3 replicas for 1000 users <br/>
![](https://github.com/airavata-courses/Rangers/blob/master/JMeter/email1000.png) <br/> <br/>

### We have observed that our UI gives a large throughput, however, our other microservices do not. <br/>
### Microservice Capacity: <br/>
<table>
<tr><td>Microservice</td>	<td>Capacity</td></tr>
<tr><td>UI</td>	<td>17000</td></tr>
<tr><td>Rooms</td>	<td>10000</td></tr>
<tr><td>Notify</td>	<td>300</td></tr>
</table>

### To improve throughput, we can increase the replicas.



