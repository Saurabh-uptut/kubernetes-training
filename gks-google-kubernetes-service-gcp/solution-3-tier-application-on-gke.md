# Solution - 3-tier application on GKE

Here is the solution of the 3-tier application on GKE Cluster.

1. Create the following files in the project directory.

```
touch frontend-deploy.yml

touch backend-deploy.yml

touch db-deploy.yml

touch loadbalancer-frontend.yml

touch loadbalancer-backend.yml

touch cluster-ip-db.yml

touch ingress.yml
```

2. Copy the following code in frontend-deploy.yml

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-deploy
  labels:
    app: frontend-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend-app
  template:
    metadata:
      name: frontend-app
      labels:
        app: frontend-app
    spec:
      volumes:
        - name: pvc-config
          persistentVolumeClaim:
            claimName: pvc-basic3tier
      containers:
        - name: frontend-app
          image: saurabhd2106/frontend-3tier
          ports:
            - containerPort: 80
          volumeMounts:
            - mountPath: "configs"
              name: pvc-config
```

2. Copy the below code in backend-deploy.yml

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-deploy
  labels:
    app: backend-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend-app
  template:
    metadata:
      name: backend-app
      labels:
        app: backend-app
    spec:
      containers:
        - name: backend-app
          image: saurabhd2106/backend-3tier
          ports:
            - containerPort: 80
```

3. Copy the below code in db-deploy.yml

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

4. Copy the below code in loadbalancer-frontend.yml

```
apiVersion: v1
kind: Service
metadata:
  name: loadbalancer-service
spec:
  type: LoadBalancer
  ports:
    - port: 80
      targetPort: 80
  selector:
    app: frontend-app
```

4. Copy the below code in loadbalancer-backend.yml

```
apiVersion: v1
kind: Service
metadata:
  name: lb-backend-service
spec:
  type: LoadBalancer
  ports:
    - port: 80
      targetPort: 80
  selector:
    app: backend-app
```

4. Copy the below code in db-cluster.yml

```
apiVersion: v1
kind: Service
metadata:
  name: lb-backend-service
spec:
  type: LoadBalancer
  ports:
    - port: 80
      targetPort: 80
  selector:
    app: backend-app
```

4. Copy the below code in ingress.yml

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: multi-ingress
spec:
  rules:
  - http:
      paths:
      - path: /*
        pathType: ImplementationSpecific
        backend:
          service:
            name: loadbalancer-service
            port:
              number: 80
      - path: /backend/*
        pathType: ImplementationSpecific
        backend:
          service:
            name: lb-backend-service
            port:
              number: 80
```

Apply all the changes

```
kubectl apply -f <filename.yml>
```
