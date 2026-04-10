# File Store PVC



Update the Cluster to enable FileStore PV

```
gcloud container clusters update sg-cluster1 \
--location us-central1 \
   --update-addons=GcpFilestoreCsiDriver=ENABLED
```

Create a fully managed File Store.

1. Search for FileStore service in Google Cloud.&#x20;
2. Click on Create instance.
3. Enter the details asked. Choose the service tier as Basic\_HHD
4. Click Create. It will take around 5-10 mins to create the file store.

Let us now create the PV and PVC. Create a file with the name pv-filestore.yml and update the code as below.

```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: file-store-pv
spec:
  storageClassName: ""
  capacity:
    storage: 1Ti
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  volumeMode: Filesystem
  csi:
    driver: filestore.csi.storage.gke.io
    volumeHandle: "modeInstance/us-central1-a/filestore-instance-sg/filesharesg"
    volumeAttributes:
      ip: 10.53.244.154
      volume: filesharesg
---
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: podpvc
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: ""
  volumeName: file-store-pv
  resources:
    requests:
      storage: 1Ti
```

Update the volumeName, volumeHandle as per your Filestore

Also, update your nginx.yml file to use this new pv and pvc.

Verify the execution using the same approach as in the last PVC task.
