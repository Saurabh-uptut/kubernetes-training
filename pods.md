# Pods

By the end of this lesson, you will be able to:

To deploy a container on Kubernetes, it has to be wrapped as a POD. A Pod is a lightweight wrapper that allows containers to be scheduled on Kubernetes.

A pod definition is defined in a pod.yml file.

Sample Pod definition -

```
apiVersion: v1 
kind: Pod  
metadata: 
  name: myapp-pod
  labels: 
    app: myapp         
spec:
  containers: 
    - name: web
      image: nginx:latest
      ports:
        - containerPort: 80

```

The _kind_ and _apiVersion_ fields tell Kubernetes the type and version of the object you're deploying. In this case, we're telling Kubernetes to create a new Pod based on version 1 of the Pod specification.

The _metadata_ block gives the Pod a name and a label. We'll use the name later to help us identify the Pod when it's running, and we'll use the label to connect it to a load balancer.

The _spec_ section defines the containers the Pod will run. This Pod runs a single container, web, with an Nginx image.

The recommended way to deploy a new Pod is with the `kubectl apply` command. This sends the Pod's YAML file to Kubernetes, and the control plane takes care of deploying it.

Deploy the Pod with the following command.

```
kubectl apply -f pod.yml
```

The command sent the pod.yml file to the API server, where the request was authenticated and authorized using the credentials from your kubeconfig file. After that, Kubernetes persisted the Pod definition to the cluster store and the scheduler allocated it to a worker node.

Run the following command to list any existing Pods on your cluster.

```
kubectl get pods
```

**Inspect the app**

kubectl provides the get and describe commands to query the configuration and state of objects.

```
kubectl describe pod myapp-pod
```

The Pod is up and running and it has an IP address. However, this is an internal IP address that's not accessible from outsied the cluster.
