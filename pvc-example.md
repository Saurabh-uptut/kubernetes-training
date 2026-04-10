# PVC Example

Let us now test the Persistent Volume and Persistent Volume Claim on Google Cloud

`PersistentVolume` resources are used to manage durable storage in a cluster. In GKE, a `PersistentVolume` is typically backed by a persistent disk. You can also use other storage solutions like NFS. [Filestore](https://cloud.google.com/filestore/docs) is a NFS solution on Google Cloud. To learn how to set up a Filestore instance as an NFS PV solution for your GKE clusters, see [Access Filestore instances with the Filestore CSI driver](https://cloud.google.com/filestore/docs/csi-driver) in the Filestore documentation.

Another storage option is [Cloud Volumes Service](https://cloud.google.com/architecture/partners/netapp-cloud-volumes/overview). This product is a fully managed, cloud-based data storage service that provides advanced data management capabilities and highly scalable performance.

### Dynamically provision PersistentVolumes <a href="#dynamic_provisioning" id="dynamic_provisioning"></a>

Most of the time, you don't need to configure objects or create Compute Engine persistent disks directly. Instead, you can create a `PersistentVolumeClaim` and Kubernetes automatically provisions a persistent disk for you.

### Demo

1. Create a new file with the name pvc-dynamic.yml and copy the code below.

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-demo
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: standard-rwo
```

2. Create another file, say nginx.yml, and add the code below. In this code, we use the persistent volume claim to claim some of the storage. `/usr/share/nginx/html` folder is mounted with the volume.

```
kind: Pod
apiVersion: v1
metadata:
  name: pod-demo
  labels:
    app: pod-demo
spec:
  volumes:
    - name: pvc-demo-vol
      persistentVolumeClaim:
       claimName: pvc-demo
  containers:
    - name: pod-demo
      image: nginx
      resources:
        limits:
          cpu: 10m
          memory: 80Mi
        requests:
          cpu: 10m
          memory: 80Mi
      ports:
        - containerPort: 80
          name: "http-server"
      volumeMounts:
        - mountPath: "/usr/share/nginx/html"
          name: pvc-demo-vol
```

3. Add a `loadbalancer` service to expose it externally.

```
apiVersion: v1
kind: Service
metadata:
  name: loadbalancer-service-node
spec:
  type: LoadBalancer
  ports:
    - port: 80
      targetPort: 80
  selector:
    app: pod-demo
```

4. Let us now verify the persistent volume. Connect to your pod using `kubectl exec` command.

```
kubectl exec -it <pod_name> /bin/bash
```

To get the pod name execute:

```
kubectl get pods
```

5. Create an index.html file.

```
echo " This pod is running in kubernetes" > /usr/share/nginx/html/index.html
```

6. Verify the execution by navigating to the external IP of the load balancer on your browser. `http://<external_ip>`. You will see the content of the index.html appears on the screen.
7. Now, delete the pod.

```
kubetcl delete -f nginx.yml
```

8. Recreate the deployment.

```
kubectl apply -f nginx.yml
```

9. Verify the execution by navigating to the external IP of the load balancer on your browser. `http://<external_ip>`. You will see the content of the index.html appears on the screen. This shows that the data persists even after the pods are deleted
