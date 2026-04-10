# TASK 1 - Deploying a Single app on kubernetes

In this task, we will run the containerised Java application on Kubernetes cluster

[Sample application](https://github.com/saurabhd2106/sample-java-springboot-app.git)

**Overview of the Application**

This application is a sample Spring Boot Application built with Maven. The src folder has all the application code.

All the dependencies for the application are defined in pom.xml.

To run this application, you can execute the below command:

```
./mvnw spring-boot:run
```

**Complete the steps below to containerise (or dockerise) the application.**

1. Clone the source code repository.
2. Create a new file called `Dockerfile` in the root directory and add the code below:

```
FROM openjdk:17-jdk-alpine
 
WORKDIR /app

EXPOSE 8080
 
COPY .mvn/ .mvn
COPY mvnw pom.xml ./
RUN ./mvnw dependency:go-offline
 
COPY src ./src
 
CMD ["./mvnw", "spring-boot:run"]
```

Create the docker image using `docker build` command.

```
docker build -t <username>/sample-java-app .

```

Push the image to the DockerHub registry.

```
docker push <username>/sample-java-app

```

#### Deploy the application on Kubernetes

1. Create a new file with the name `app-deployment.yml`. This is the manifest file to define deployment definition. Add the code below.

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sample-java-app-deploy
  labels:
    app: sample-java-app

spec:
  replicas: 3
  selector:
    matchLabels:
      app: sample-java-app
  template:
    metadata:
      name: sample-java-app
      labels:
        app: sample-java-app
    spec:
      containers:
        - name: sample-java-app
          image: saurabhd2106/sample-java-app
          ports:
            - containerPort: 8080
```

2. Verify the Pods are running

```
kubectl get pods
```

3. Create a service file to expose the application outside the cluster. We will create a load balancer service.

```
apiVersion: v1
kind: Service
metadata:
  name: loadbalancer-service
spec:
  type: LoadBalancer
  ports:
    - port: 80
      targetPort: 8080
  selector:
    app: sample-java-app
```

4. Verify the service is up and running

```
kubectl get services
```

5. Verify the application is up and running by navigating to the `http://<cluster_ip>`

This will show your application up and running.
