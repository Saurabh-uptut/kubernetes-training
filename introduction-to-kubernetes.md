# Introduction to Kubernetes

Kubernetes is an open-source container orchestration engine designed for automating the cloud-native microservices applications. This open-source project is hosted by the Cloud Native Computing Foundation (CNCF).

We have already discussed _Microservices_ in the docker session.

So what is a cloud-native application?

A _Cloud-native_ app must:

1. Self-heal
2. Scale on demand
3. Support Rolling updates

Scaling on demand is the ability for an application and associated infrastructure to grow and shrink automatically to meet requirements.

For example, an online retail app might need to scale up infrastructure and application resources during holiday periods. If configured correctly, Kubernetes can automatically scale applications and infrastructure according to demand.

Not only does this help businesses react more quickly to unexpected changes, it also reduces infrastructure costs when scaling down.

Kubernetes can also _self-heal_ applications. You tell Kubernetes what an app should look like, such as how many instances of each microservice. Kubernetes records this as desired state and watches the app to make sure it always matches desired state. When things change, such as a microservice failing, Kubernetes notices this and spins up a replacement. We call this self-healing or resiliency.

_Rolling updates_ is the ability to update parts of an application without taking it offline and impacting consumers.

_Please note that - Cloud-native has almost nothing to do with the public cloud._

For example, deploying a monolithic application to the cloud does not make it cloud-native. Whereas a microservices application that self-heals, automatically scales and does rolling updates, deployed to your on-premises datacenter is cloud native. We call applications cloud-native because they possess the attributes we associate with public clouds - resilient, elastic, alwaws on.

**Features of Kubernetes**

* **AutoScaling :** Kubernetes supports two types of autoscaling horizontal and vertical scaling for large-scale production environments which helps to reduce the downtime of the applications.
* **Auto Healing :** Kubernetes supports auto healing which means if the containers fail or are stopped due to any issues, with the help of Kubernetes components(which will talk in upcoming days), containers will automatically repaired or heal and run again properly.
* **Load Balancing :** With the help of load balancing, Kubernetes distributes the traffic between two or more containers.
* **Platform Independent :** Kubernetes can work on any type of infrastructure whether it’s On-premises, Virtual Machines, or any Cloud.
* **Fault Tolerance :** Kubernetes helps to notify nodes or pods failures and create new pods or containers as soon as possible
* **Rollback :** You can switch to the previous version.
* **Health Monitoring of Containers :** Regularly check the health of the monitor and if any container fails, create a new container.
* **Orchestration :** Suppose, three containers are running on different networks (On-premises, Virtual Machines, and On the Cloud). Kubernetes can create one cluster that has all three running containers from different networks.
