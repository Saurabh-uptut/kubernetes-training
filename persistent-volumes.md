# Persistent Volumes

Kubernetes supports `Persistent Volumes`. With Persistent Volumes, data is persisted regardless of the lifecycle of the application, container, Pod, Node, or even the cluster itself.

A `Persistent Volume (PV)` object represents a storage volume that is used to persist application data. A PV has its own lifecycle, separate from the lifecycle of Kubernetes Pods.

A `PV` essentially consists of two different things:

* A backend technology called a PersistentVolume
* An access mode tells Kubernetes how the volume should be mounted.

A `PV` is an abstract component, and the actual physical storage must come from somewhere.

Here are a few examples:

* `csi`: Container Storage Interface (CSI) → (for example, Amazon EFS, Amazon EBS, Amazon FSx, etc.)
* `iscsi`: iSCSI (SCSI over IP) storage
* `local`: Local storage devices mounted on nodes
* `nfs`: Network File System (NFS) storage

**Access mode**

The access mode is set during PV creation and tells Kubernetes how the volume should be mounted. Persistent Volumes support three access modes:

* `ReadWriteOnce`: Volume allows read/write by only one node at the same time.
* `ReadOnlyMany`: Volume allows read-only mode by many nodes at the same time.
* `ReadWriteMany`: Volume allows read/write by multiple nodes at the same time.

**Persistent Volume Claims**

A PersistentVolumeClaim (PVC) is a request for storage by a user. It is similar to a Pod.

Pods consume node resources and PVCs consume PV resources. Pods can request specific levels of resources (CPU and Memory). Claims can request specific size and access modes (e.g., they can be mounted ReadWriteOnce, ReadOnlyMany, ReadWriteMany, or ReadWriteOncePod).

_PVs are resources in the cluster. PVCs are requests for those resources and also act as claim checks to the resource._

The separation between PV and PVC relates to the idea that there are two types of people in a Kubernetes environment:

* _Kubernetes administrator_: this person is supposed to maintain the cluster, operate it, and add computational resources such as persistent storage.
* _Kubernetes application developer_: this person is supposed to develop and deploy the application.

**Provisioning using Amazon EFS**

Let’s create an Amazon EFS file system first `(myEFS1)` in the AWS Management Console and keep a note of the FileSystemId, since we will need this while creating the PV in the next step.

```
#pv.yml
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: efs-pv
spec:
  capacity:
    storage: 5Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteOnce
  storageClassName: ""
  persistentVolumeReclaimPolicy: Retain
  csi:
    driver: efs.csi.aws.com
    volumeHandle: fs-073d77123471b2917

```

Create the Persistent Volume:

```
kubectl apply -f pv.yml
```

Get the PV:

```
kubectl get pv efs-pv
```

The PV status is Available, but it is not yet bound with any PVC. Next, we create the persistent volume claim (PVC):

```
#pvc.yaml
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: efs-claim
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: ""
  resources:
    requests:
      storage: 5Gi

```

Implement the PV Claim

```
kubectl apply -f pvc.yaml
```

Use the persistent Volume:

```
#pod.yaml
---
apiVersion: v1
kind: Pod
metadata:
  name: efs-app
spec:
  containers:
  - name: app
    image: centos
    command: ["/bin/sh"]
    args: ["-c", "while true; do echo $(date -u) >> /data/out.txt; sleep 2; done"]
    volumeMounts:
    - name: persistent-storage
      mountPath: /data
  volumes:
  - name: persistent-storage
    persistentVolumeClaim:
      claimName: efs-claim

```

Create the POD -

```
kubectl apply -f pod.yaml
```

You can verify that data is written onto the Amazon EFS filesystem using `kubectl`.

```
kubectl exec -ti efs-app -- tail -f /data/out.txt
```
