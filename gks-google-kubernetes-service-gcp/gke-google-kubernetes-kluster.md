# GKE - Google Kubernetes Kluster

In this session, we will learn how to interact with Google Kubernetes Cluster.

Pre-Requisite:

1. Valid GCloud user with permissions

_NOTE - Please uninstall k3s server before trying this task_

You can uninstall k3s using the below command -

```
/usr/local/bin/k3s-uninstall.sh
```

2. Make sure to install kubectl

```
sudo apt install kubectl -y
```

#### Install gcloud:

Follow the below steps to install gcloud on your Ubuntu Machine.

{% code overflow="wrap" %}
```
sudo apt-get update

sudo apt-get install apt-transport-https ca-certificates gnupg curl

curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg

echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list

sudo apt-get update && sudo apt-get install google-cloud-cli
```
{% endcode %}

Verify the installation by running the below command -

```
gcloud --version
```

Login to gcloud -

Type the below command -

```
gcloud auth login
```

This will open up the browser and enter the credentials to provide access.

Next, set the default project&#x20;

```
gcloud config set project <project_name>
```

### Install required Plugins

To work with kubectl and GKE we need gke-gcloud-auth-plugin. It can be installed with below command.

```
  gcloud components install gke-gcloud-auth-plugin
```

If the above command gives you error, run the below command.

```
sudo apt install google-cloud-cli-gke-gcloud-auth-plugin -y
```

### Create a Cluster

1. Log in to Google Cloud through your browser with your valid credentials
2. Navigate to GKE
3. Create a new Cluster, enter the name, and keep all other configurations as it is
4. This step will take around 5 mins to create a cluster.

### Connect to the Cluster -

1. Select the cluster created above and click on the connect button on the top bottom.
2. Copy the command that shows up on the modal. It looks similar to below command.

{% code overflow="wrap" %}
```
gcloud container clusters get-credentials sg-cluster1 --region us-central1 --project kubernetes-training-423315
```
{% endcode %}
