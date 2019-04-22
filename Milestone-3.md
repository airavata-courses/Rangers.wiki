## Milestone 3 tasks

*  Containerized each microservice through Docker 
*  Setup Kubernetes Master-Slave integration
*  CI/CD using Jenkins to build, test and deploy containers on Kubernetes Master Server
*  Also tested for fault tolerance using Kube Monkey

## Detailed Information

### Containerized each  microservice via Docker 

All docker images are stored on DockerHub. 

### Setup Kubernetes Master-Slave integration

* Created a Kubernetes cluster with the master set up on an Ubuntu 18.04 Quad flavor instance.
*  Two slave Kubeternes machines to run the containers in its pods.
*  Kube master handled the deployment of the containers and the replicas on the slave nodes.

## Steps to run the project
 
* Jenkins Server: http://149.165.157.130:8080 
* UI URL: http://149.165.171.144:30010

* Kubernetes Branch: https://github.com/airavata-courses/Rangers/tree/kubernetes
* Master IP:  149.165.171.144
* Slave IP 1: 149.165.171.136  
* Slave IP 2: 149.165.171.59
