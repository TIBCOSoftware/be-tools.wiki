You can run TIBCO BusinessEvents application on Microsoft Azure based Kubernetes cluster and monitor them by using TIBCO BusinessEvents Enterprise Administrator Agent. Also manage business rules through WebStudio by running RMS on Microsoft Azure based Kubernetes cluster. For AKS details, refer to [AKS Cluster](https://docs.microsoft.com/en-us/azure/aks/).

## Pre Requisites
* Install [az cli](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
* Install [kubectl](https://kubernetes.io/docs/tasks/tools/)
* Login to azure account using az cli 
    ```
    az login
    ```


## Registry Setup
* Login into Azure Portal and create docker [docker registry doc](https://learn.microsoft.com/en-us/azure/container-registry/).
* Login to [docker registry](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-get-started-docker-cli?tabs=azure-cli#log-in-to-a-registry), tag and push [docker images](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-get-started-docker-cli?tabs=azure-cli#pull-the-image-from-your-registry)

## Cluster Setup
* Create a Linux based [AKS cluster](https://docs.microsoft.com/en-us/azure/aks/)
* To connect to aks kubernetes cluster, refer to [doc](https://learn.microsoft.com/en-us/azure/aks/learn/quick-kubernetes-deploy-portal?tabs=azure-cli#connect-to-the-cluster)

    ```
    az aks get-credentials --resource-group $RESOURCE_GROUP --name $CLUSTER_NAME
    ```
* For Example, if your resource group is `sampleresourcegroup` and cluster name is `sample-cluster`,execute the below command.
    ```
    az aks get-credentials --resource-group sampleresourcegroup --name sample-cluster
    ```

* You can now try connecting to cluster by running. 
    
    ```
    kubectl get nodes
    ```

## Next Steps

* How to deploy TIBCO BusinessEvents application is available [here](Deployments)

**Note:**
* If you have configured cluster successfully, nodes list will be displayed in the terminal output. 

* Microsoft Azure provides two storage options for [persistent volumes](https://learn.microsoft.com/en-us/azure/aks/azure-csi-disk-storage-provision)
    -   *Azure Disks* - Available for access to single node with the ReadWriteOnce privilege.
    -   *Azure Files* - Available for access to multiple nodes and pods, user need to provide Azure storage account to new storage class and provision pv and pvc's.


## Delete Cluster Setup

* Navigate to [Azure Portal](https://portal.azure.com) and choose kubernetes Services-> Select Cluster-> Delete
