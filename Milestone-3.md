## Task accomplished in this milestone

*  Containerized each service using Docker 
*  Setup Kubernetes Master-Slave integration
*  CI/CD using Apache Jenkins to build, test and deploy containers on Kubernetes Master
*  Performed fault tolerance steps using Kube Monkey (Kubernetes variant of Chaos Monkey) 

## Detailed Information

### Containerized each  microservice service using Docker 

All the microservices were containerized using Docker and stored on DockerHub. 

### Setup Kubernetes Master-Slave integration

* We created a Kubernetes cluster. The master was set up on an Ubuntu 18.04 Quad flavor instance.
* We also set up 2 slave Kubeternes machines to run the containers in its pods.
* Kubernetes master handled the deploying of containers and the replicas on the slave nodes.

## Steps to run the project
 
* Jenkins Server: http://149.165.157.130:8080 (Credentials have been mailed to the peer reviewers and AIs)

* Kubernetes Branch: https://github.com/airavata-courses/Rangers/tree/kubernetes
* Master IP:  149.165.171.144
* Slave IP 1: 149.165.171.136  
* Slave IP 2: 149.165.171.59
* Check KubeMonkey logs to see different microservices being terminated and check deployment logs to see how the respective pods were killed and new pods were spawned almost immediately.

