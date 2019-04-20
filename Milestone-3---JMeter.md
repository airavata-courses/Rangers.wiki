# Load Balance testing on microservices using JMeter <br/>


We started with testing the load on the UI, then went on to our different microservices such as Notify and Room Service.
The throughput/second and error rate for UI for 3 replicas: <br/>
<table>
<th> <td>Request</td>	<td>Error rate</td>	<td>Throughput/minute </td> </th>
<tr> <td>5000</td>	<td>0.0</td>	        <td>11939.348 </td></tr>
<tr> <td>7000</td>	<td>0.0</td>	        <td>13821.245 </td></tr>
<tr> <td>10000</td>	<td>0.0</td>	        <td>20383.204 </td></tr>
</table>


##Output:
##UI for 3 replicas for 5000 users
![](https://github.com/airavata-courses/Rangers/blob/master/JMeter/ui5000.png)

##UI for 3 replicas for 7000 users
![](https://github.com/airavata-courses/Rangers/blob/master/JMeter/ui7000.png)

##UI for 3 replicas and 10000 users
![](https://github.com/airavata-courses/Rangers/blob/master/JMeter/ui10000.png)