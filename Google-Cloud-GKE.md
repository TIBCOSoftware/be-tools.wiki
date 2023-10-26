You can run TIBCO BusinessEvents application on Microsoft Azure based Kubernetes cluster and monitor them by using TIBCO BusinessEvents Enterprise Administrator Agent. Also manage business rules through WebStudio by running RMS on Google Kubernetes Engine(GKE). For GKE details, refer to [Google Kubernetes Engine](https://cloud.google.com/kubernetes-engine)

## Pre Requisites
* Install [gcloud-cli](https://cloud.google.com/sdk/docs/install)
* Install [gke-gcloud-auth-plugin](https://cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl#install_plugin) for kubernetes cluster credentials setup
* Install [kubectl](https://kubernetes.io/docs/tasks/tools/)

## Registry Setup
* Login into Google Cloud and create docker [artifact registry](https://cloud.google.com/artifact-registry).
* Authorize gcloud cli using `gcloud auth login`
* Login to [docker registry](https://cloud.google.com/artifact-registry/docs/docker/authentication), tag and push [docker images](https://cloud.google.com/artifact-registry/docs/docker/pushing-and-pulling)

## Cluster Setup
* Create a [cluster](https://cloud.google.com/kubernetes-engine/docs/concepts/types-of-clusters)
* To configure gcloud cli, follow the [doc](https://cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl)

    ```
    gcloud container clusters get-credentials CLUSTER_NAME \
        --region=COMPUTE_REGION
    ```
* For Example, if your cluster name is `sample-cluster` and region is `us-central1-f`,execute the below command.
    ```
    gcloud container clusters get-credentials sample-cluster --location=us-central1-f
    ```

* After completing all the steps, you can now try connecting to cluster by running. 
    
    ```
    kubectl get nodes
    ```
**Note:** If you have configured cluster successfully, nodes list will be displayed in the terminal output. 

## Next Steps

* How to deploy TIBCO BusinessEvents application is available [here](Deployments)


## Delete Cluster Setup

* Navigate to [Google Cloud console](https://console.cloud.google.com/) and choose kubernetes Engine-> select cluster-> delete cluster