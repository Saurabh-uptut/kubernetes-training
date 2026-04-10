# Services in Kubernetes

In a Kubernetes cluster, each Pod has an internal IP address. But the Pods in a Deployment come and go, and their IP addresses change. So, it doesn't make sense to use Pod IP addresses directly. With a Service, you get a stable IP address that lasts for the life of the Service, even as the IP addresses of the member Pods change.

A Service also provides load balancing. Clients call a single, stable IP address, and their requests are balanced across the Pods that are members of the Service.

Services match a set of Pods using labels and selectors, a grouping primitive that allows logical operation on objects in Kubernetes. Labels are key/value pairs attached to objects and can be used in any number of ways:

Designate objects for development, test, and production Embed version tags. Classify an object using tags

**Types of Kubernetes Services**

There are three types of Services:

1. **ClusterIP (default)**: Exposes the Service on an internal IP in the cluster. This type makes the Service only reachable from within the cluster.

<figure><img src=".gitbook/assets/image-5.png" alt=""><figcaption></figcaption></figure>

```
apiVersion: v1
kind: Service
metadata:
  name: clusterip-service
spec:
  type: ClusterIP
  ports:
    - port: 80
      targetPort: 3000
  selector:
    app: sample-node-app

```

2. **NodePort**: Exposes the Service on the same port of each selected Node in the cluster using NAT. Makes a Service accessible from outside the cluster using :. Superset of ClusterIP.

<figure><img src=".gitbook/assets/image-6.png" alt=""><figcaption></figcaption></figure>

Sample NodePort Service menifest file -

```
apiVersion: v1
kind: Service
metadata:
  name: nodeport-service
spec:
  type: NodePort
  ports:
    - port: 80
      targetPort: 3000
      nodePort: 30008
  selector:
    app: sample-node-app

```

3. **LoadBalancer**: Creates an external load balancer in the current cloud (if supported) and assigns a fixed, external IP to the Service. Superset of NodePort.

<figure><img src=".gitbook/assets/image-7.png" alt=""><figcaption></figcaption></figure>

Sample Load Balancer Menifest file:

```
apiVersion: v1
kind: Service
metadata:
  name: loadbalancer-service
spec:
  type: LoadBalancer
  ports:
    - port: 80
      targetPort: 3000
  selector:
    app: sample-node-app
```

The NodePort type is an extension of the ClusterIP type. So a Service of type NodePort has a cluster IP address.

The LoadBalancer type is an extension of the NodePort type. So, a Service of the type LoadBalancer has a cluster IP address and one or more nodePort values.
