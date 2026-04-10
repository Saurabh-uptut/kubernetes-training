# Deployments

A Kubernetes _Deployment_ tells Kubernetes how to create or modify instances of the pods that hold a containerized application.

Deployments can help to efficiently scale the number of replica pods, enable the rollout of updated code in a controlled manner, or roll back to an earlier deployment version if necessary.

Deployments are defined in YAML manifest files.

Sample Deployment manifest file:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sample-node-app-deploy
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

This nesting, or wrapping, is important in understanding how each level adds something else:

* The application is at the center
* The container adds the OS and app dependencies
* The Pod adds metadata so it can be scheduled on Kubernetes
* The Deployment adds cloud-native features such as self-healing, scaling, and rollouts

**How Deployments work**

There are two main parts to Deployments.

1. The object
2. The controller

At the highest level, the object holds the definition, whereas the controller implements it and ensures it runs properly.

**Consider a quick example.**

You have a Deployment YAML that defines a Pod and requests five replicas.

You use kubectl to post it to the API server, and five Pods get scheduled to the cluster.

At this point, the desired state and observed state are in sync—you asked for five Pods, and you've got five Pods. But let's say a node fails, and you drop from five Pods to four. The observed state no longer matches the desired state.

Without Kubernetes, this would be a problem, and somebody would need to fix it. However, the Kubernetes Deployment controller constantly watches the cluster and will notice the change. It knows you desire five Pods, but it can only observe four. So, it'll start a new Pod to bring observed state back into sync with desired state.

The technical term for this is _reconciliation_, but we often call it _self-healing_.

Let us test this.

Let us execute the deployment created above.

1. Create a new file with the name deployment.yml and copy the code below.

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sample-node-app-deploy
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

2. Apply the deployment. Execute the code below.

```
kubctl apply -f deployment.yml
```

3. This will deploy 3 replicas of the above application. Check the status by running

```
kubectl get pods
```

This means observed state matches desired state, and there's no more work for the Deployment controller to do. However, it keeps running in the background, watching the state of the Deployment.

**Pod failure**

As with all software, Pods can crash and fail. However, if they're managed by a Deployment controller, Kubernetes will attempt to recover from failures by starting new Pods to replace failed ones.

Run athe  `kubectl delete pod` command to manually the delete one of the Pods. You'll need to use a Pod name from your environment, and it may take a few seconds for the Pod to delete.

`kubectl delete pod <pod name>`

As soon as the Pod is deleted, observed state will drop to four and no longer match the desired state of three. The Deployment controller will notice this and automatically start a new one, taking the observed number of Pods back to three.

List the Pods again to see if a new one has been started.

```
kubectl get pads
```

Kubernetes self-healed without any manual interventions.

**Scale Up and Scale Down**

The are two ways of scaling the application when demand increases:

1. Declarative - Update the YAML and apply the changes to upscale or downscale the application replicas.
2. Imperative - Using kubectl scale command.

```
kubectl scale --replicas 10 deployment/<name of the deployment>
```

The decelarative method is the preferred method, especially in production.

**The role of labels**

Deployments use labels to ensure they only ever manage the Pods they created.

<figure><img src=".gitbook/assets/labels.png" alt=""><figcaption></figcaption></figure>

Every time a Deployment creates a Pod, it gives the new Pod a label. It then uses this label to know which Pods it created and can manage.

For example, the Figure above shows a single Deployment and five Pods. However, only four of the Pods were created by the Deployment and have its label.

The one on the far right has a different label and isn't managed by the Deployment.
