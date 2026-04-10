# Project - Deploy a 3-tier application on Kubernetes

In this lab session, deploy a 3 tier application on Kubernetes

The sample application has a backend application built-in “.Net core”. A frontend application was built with HTML, CSS, and JavaScript, and the database used Postgres.

Application link - [3 Tier Web Application](https://github.com/saurabhd2106/3-tier-application.git)

* The backend application code can be accessed under Basic3Tier.API repo.
* The frontend application code can be accessed under Basic3Tier.UI repo.
* The database is a "PostgreSQL" database.

#### TASK 1 - Containers all microservices

1. Create the containers of the frontend, backend and database. (You can use the same code that you used in the Docker Training).
2. Make sure the application is running with docker deployment and all the communication is also working.

#### TASK 2 - Deploy the application on Kubernetes

1. Create three deployment manifest files, one each for frontend, backend, and database.
2. Deploy one pod of frontend, three pods of backend and one pod of the database.
3. Create a NodePort Service to expose “frontend application”
4. Create a NodePort Service to expose “backend application”
5. Create a ClusterIP Service to connect frontend and backend applications
6. Create a ClusterIP Service to connect the backend with the database.
7. Create a load balancer to expose the frontend application.
8. Use Persistent Volume on Amazon EFS to store the Postgres data.
