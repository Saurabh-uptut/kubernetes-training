# ReplicaSet

A ReplicaSet's purpose is to maintain a stable set of replica Pods running at any given time. As such, it is often used to guarantee the availability of a specified number of identical Pods.

A ReplicaSet is defined with fields, including a _selector_ that specifies how to identify Pods it can acquire, a _number of replicas_ indicating how many Pods it should maintain, and a _pod template_ specifying the data of new Pods it should create to meet the number of replicas criteria.

A ReplicaSet then fulfils its purpose by creating and deleting Pods as needed to reach the desired number. When a ReplicaSet needs to create new Pods, it uses its Pod template.

Create a new manifest file say `replica-set.yml` and copy the code below.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: sample-node-app-rs
  labels:
    app: sample-node-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: sample-node-app
  template:
    metadata:
      name: sample-node-app
      labels:
        app: sample-node-app
    spec:
      containers:
        - name: sample-node-app
          image: saurabhd2106/sample-node-app
          ports:
            - containerPort: 3000

```

Execute the below command to create the defined ReplicaSet and the Pods that it manages.

```
kubectl apply -f replica-set.yml
```
