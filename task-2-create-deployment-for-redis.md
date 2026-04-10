# TASK 2 - Create Deployment for Redis

In this task, we will deploy Redis db on the Kubernetes cluster.

* image redis:4-alpine
* Container exposes port 6379
* 1 replica
* Assign the label “app: redis” to the Pods
* Create a service that exposes port 6379 as a ClusterIP
* The service's selector points to “app: redis”
* The service's name should be “redis”
* Verify by exec into the redis pod and execute:

```
redis-cli -h redis
> info
```

#### Solution -&#x20;

1. Create a new folder with the name `sample-redis-app`
2. Add a new manifest file `redis-deploy.yml` and add the below code.

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-deploy
  labels:
    app: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      name: redis
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:latest
          ports:
            - containerPort: 6379

```

3. Add another manifest file `service.yml` and add below code:

```
apiVersion: v1
kind: Service
metadata:
  name: redis
spec:
  type: ClusterIP
  ports:
    - port: 6379
      targetPort: 6379
  selector:
    app: redis
```

4. Apply both the manifest files.

```
kubectl apply -f redis.yml

kubectl apply -f service.yml
```
