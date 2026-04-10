# ConfigMaps

A ConfigMap is an API object used to store non-confidential data in key-value pairs. [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) can consume ConfigMaps as environment variables, command-line arguments, or as configuration files in a [volume](https://kubernetes.io/docs/concepts/storage/volumes/).

A ConfigMap allows you to decouple environment-specific configuration from your [container images](https://kubernetes.io/docs/reference/glossary/?all=true#term-image), so that your applications are easily portable.

There are four different ways that you can use a ConfigMap to configure a container inside a Pod:

1. Inside a container command and args
2. Environment variables for a container
3. Add a file in read-only volume, for the application to read
4. Write code to run inside the Pod that uses the Kubernetes API to read a ConfigMap

### ConfigMap for Environment variable.

There are two steps involved.

1. Create a ConfigMap
2. Inject into the POD.

Let us see an example. To deploy a Postgres Database. You need to pass the username and password and environment variable. See the deployment manifest file for the same.

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: db-deploy
  labels:
    app: db-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: db-app
  template:
    metadata:
      name: db-app
      labels:
        app: db-app
    spec:
      containers:
        - name: basic-3tier-postgres
          image: postgres:latest
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_USER
              value : postgres
            - name: POSTGRES_PASSWORD
              value : admin123
            - name: POSTGRES_DB
              value: basic3tier
```

We will now move the environment variables to a separate manifest file for configMap.

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  POSTGRES_USER: postgres
  POSTGRES_PASSWORD: admin123
  POSTGRES_DB: basic3tier
```

Update the Deployment manifest file with the following code to read the environment variables from ConfigMap.

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: db-deploy
  labels:
    app: db-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: db-app
  template:
    metadata:
      name: db-app
      labels:
        app: db-app
    spec:
      containers:
        - name: basic-3tier-postgres
          image: postgres:latest
          ports:
            - containerPort: 5432
          envFrom:
            - configMapRef:
                name: app-config
            
```

You can verify this code by connecting to the Postgres database using a tool like `pgadmin`.

