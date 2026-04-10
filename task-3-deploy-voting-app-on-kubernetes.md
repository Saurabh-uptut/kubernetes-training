# TASK 3 - Deploy Voting App on Kubernetes

Deploy Voting App on k8s with desired services.

Prerequisite –

1. Make sure the Kubernetes cluster is up and running
2. The code for this application can be accessed [here](https://github.com/saurabh-coding-dojo/voting-app-k8s.git)

#### Steps to follow --

1. Create five manifest files to deploy all five microservices as Kubernetes pods.
2. Deploy 1 replica of each pod.
3. Enable connectivity as required. Look at the diagram below.
4. Create a NodePort Service to expose the “voting application”
5. Create a NodePort Service to expose the “result application”
6. Create a ClusterIP Service to connect redis database to the voting and worker app. Name the service as `redis`
7. Create a ClusterIP Service to connect `PostgreSQL` database to the worker and voting app. Name the service as `db`
8. Create a load balancer to expose the voting and result application.

Architecture Diagram –

<br>

![](https://lh7-us.googleusercontent.com/V1_r2v2fgueP4NRvE6-x6PUVP_rNFB503ria_KIXq7pXUYteY7ntAoACvlRALcLopx0g_dnnqoVLH9ssdib1sRX1-l98hczWEb47EfFuoiyXNCtqggwwgkuxq8s94NwOCnpqWFScFKTau6k8qGlkWQ)

\
The solution to this task can be accessed [here](https://github.com/saurabhd2106/votinga-app-solution-4sep/tree/main/v1)<br>
