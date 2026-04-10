# Architecture of Kubernetes

Kubernetes is a platform, cloud and vendor-neutral open-source project hosted and maintained by Cloud Native Computing Foundation (CNFC). The CNFC is a Linux Foundation project with the goal of creating a vendor-neutral cloud.

Kubernetes sits between applications and infrastructure and acts like the OS of the cloud.

<figure><img src=".gitbook/assets/kubernetes platform independent.png" alt=""><figcaption></figcaption></figure>

The diagram shows four Kubernetes installations running on four different platforms. The application can see only four Kubernetes clusters; it can't see the infrastructure below. This makes it easier to migrate applications from one Kubernetes installation to another.

#### Components in Kubernetes

**Control plane nodes and worker nodes**

A Kubernetes cluster is one or more machines with Kubernetes installed. These machines can be physical servers, virtual machines (VM), cloud instances, your laptop, Raspberry Pis, and more. Installing Kubernetes on them and connecting them together creates a cluster. We deploy applications to clusters.

we refer to machines in a Kubernetes cluster as nodes, and there are two types of nodes:

1. Control plane nodes
2. Worker nodes

The application runs on worker nodes, and internal Kubernetes system services run on Control plane nodes.

It is recommended to have multiple control plane nodes for high availability.

<figure><img src=".gitbook/assets/Components in Kubernetes.png" alt=""><figcaption></figcaption></figure>

**Control plane**

The Control plane consists of the following services:

1. API Server
2. Scheduler
3. Controller Manager
4. Store

There are many more components that we will see in future.

The _API Server_ is the only part of a Kubernetes cluster we interact directly with.

For example, commands to deploy, manage, and update apps are sent to the API server. Queries about the state of applications are also sent to the API server. In this case, the API server queries the cluster store and sends the response.

The _Scheduler_ chooses which worker nodes to run applications on.

The _Store_ is where the application and cluster state are kept.

The _Cloud controller_ integrates Kubernetes with cloud services such as storage and load balancers.

There are more control plane services, but those are the important ones.

**Worker Node**

Worker nodes are where user applications run and can be Linux or Windows. Linux apps run on Linux nodes, and Windows apps run on Windows nodes. Fortunately, a single cluster can have a mix of node types.

<figure><img src=".gitbook/assets/Worker node.png" alt=""><figcaption></figcaption></figure>

Worker nodes run two essential services:

* Kubelet&#x20;
* Container runtime

The kubelet is the main Kubernetes agent. It joins workers to the cluster and communicates with the control plane. For example, it watches the API server for new work tasks, and it sends status reports back to the API server.

The _container runtime_ manages container lifecycle events such as creating, starting, stopping, and deleting.

Kubernetes used to use Docker as its container runtime. However, in 2016, Kubernetes introduced the container runtime interface (CRI) that allows you to pick and choose different runtimes. Since then, containerd (pronounced "container dee") has replaced Docker as the default container runtime in most Kubernetes environments. It's a stripped-down version of Docker and fully supports container images created by Docker.
