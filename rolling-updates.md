# Rolling Updates

#### Zero-downtime rolling update

Whenever a new version of an application is available, we can roll out this new version one replica at a time.

**Deploy the rollout**

1. Edit the deploy yml file to configure the update settings and specify the new version of the image
2. Re-send the updated YAML file to Kubernetes
3. Observe the update process
4. Test the new version

**Edit the manifest file:**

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
  minReadySeconds: 20
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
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

You added the following six lines that tell Kubernetes how to perform the update.

```
minReadySeconds: 20
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

```

**minReadySeconds**, tells Kubernetes to wait for 20 seconds after updating each replica.

This means Kubernetes will update the first replica, wait 20 seconds, update the second replica, wait 20 seconds, update the third, etc.

Inserting waits like this gives you a chance to run tests and make sure the new replicas are working as expected.

Also, Kubernetes doesn't actually update replicas. It deletes existing replicas and replaces them with brand-new ones running the new version.

`strategy: type: RollingUpdate` ensures the strategy used when performing the update is RollingUpdate. This defaults to updating one replica at a time and is different to the Recreate strategy that deletes and replaces all Pods in one go.

`maxSurge: 1` and `maxUnavailable: 0` force Kubernetes to update one Pod at a time as follows...

`maxSurge=1` gives Kubernetes permission to add one extra Pod during the rollout process. In our case, desired state is three Pods, so this setting allows the rollout to temporarily surge to four Pods.

`maxUnavailable=0` prevents the update from going below three Pods. When combined, it force Kubernetes to add a fourth replica with the new version and then delete an existing replica running the old version. This process repeats until all three Pods are running the desired version.

Make sure you've saved the changes, then use kubectl apply to send the updated configuration file to Kubernetes.

```
 kubectl apply-f deploy.yml
```

**Monitor and check the rolling update:**

You can monitor the progress of the job with the following command.

```
kubectl rollout status deployment <deployment name>

```
